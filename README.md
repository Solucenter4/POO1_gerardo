"""
LABERINTO DE LAS ALMAS - VERSIÓN COMPACTA
Un solo archivo con todo incluido
"""

import pygame
import sys
import os
import random

# ========== CONFIGURACIÓN INICIAL ==========
pygame.init()
pygame.mixer.init()

# Configuración de pantalla
SCREEN_WIDTH = 800
SCREEN_HEIGHT = 600
screen = pygame.display.set_mode((SCREEN_WIDTH, SCREEN_HEIGHT))
pygame.display.set_caption("Laberinto de las Almas")
clock = pygame.time.Clock()

# Colores (por si no cargan las imágenes)
COLORS = {
    'background': (25, 25, 40),
    'player': (0, 200, 100),
    'enemy': (200, 50, 50),
    'soul': (255, 255, 100),
    'wall': (100, 100, 150),
    'text': (255, 255, 255)
}

# ========== CLASES DEL JUEGO ==========
class GameEntity:
    """Clase base para todos los objetos del juego"""
    def __init__(self, x, y, width, height, color=None):
        self.rect = pygame.Rect(x, y, width, height)
        self.color = color
        self.image = None
        self.loaded_image = False
        
    def load_image(self, image_path):
        """Intenta cargar una imagen, si falla usa color"""
        try:
            self.image = pygame.image.load(image_path).convert_alpha()
            self.image = pygame.transform.scale(self.image, 
                                              (self.rect.width, self.rect.height))
            self.loaded_image = True
        except:
            self.loaded_image = False
    
    def draw(self, surface):
        """Dibuja la entidad (imagen o rectángulo)"""
        if self.loaded_image and self.image:
            surface.blit(self.image, self.rect)
        elif self.color:
            pygame.draw.rect(surface, self.color, self.rect)

class Player(GameEntity):
    """Jugador principal"""
    def __init__(self, x, y):
        super().__init__(x, y, 50, 70, COLORS['player'])
        self.speed = 5
        self.velocity_y = 0
        self.jump_power = -15
        self.on_ground = False
        self.lives = 3
        self.score = 0
        self.direction = "right"
        
        # Intentar cargar sprite
        sprite_path = os.path.join("assets", "sprites", "player.png")
        if os.path.exists(sprite_path):
            self.load_image(sprite_path)
        else:
            print("⚠️ No se encontró player.png, usando color")
    
    def update(self, walls):
        """Actualiza posición del jugador"""
        keys = pygame.key.get_pressed()
        
        # Movimiento horizontal
        if keys[pygame.K_LEFT]:
            self.rect.x -= self.speed
            self.direction = "left"
        if keys[pygame.K_RIGHT]:
            self.rect.x += self.speed
            self.direction = "right"
            
        # Gravedad y salto
        self.velocity_y += 0.8  # Gravedad
        if keys[pygame.K_SPACE] and self.on_ground:
            self.velocity_y = self.jump_power
            self.on_ground = False
        
        # Aplicar velocidad vertical
        self.rect.y += self.velocity_y
        
        # Colisiones con paredes
        self.on_ground = False
        for wall in walls:
            if self.rect.colliderect(wall.rect):
                # Colisión vertical
                if self.velocity_y > 0:  # Cayendo
                    self.rect.bottom = wall.rect.top
                    self.on_ground = True
                    self.velocity_y = 0
                elif self.velocity_y < 0:  # Saltando
                    self.rect.top = wall.rect.bottom
                    self.velocity_y = 0
                
                # Colisión horizontal
                if self.rect.right > wall.rect.left and self.rect.left < wall.rect.left:
                    self.rect.right = wall.rect.left
                elif self.rect.left < wall.rect.right and self.rect.right > wall.rect.right:
                    self.rect.left = wall.rect.right
        
        # Limitar a pantalla
        self.rect.x = max(0, min(self.rect.x, SCREEN_WIDTH - self.rect.width))
        if self.rect.y > SCREEN_HEIGHT:
            self.rect.y = 0
            self.lives -= 1
            self.velocity_y = 0

class Enemy(GameEntity):
    """Enemigo básico"""
    def __init__(self, x, y, enemy_type="patroller"):
        super().__init__(x, y, 40, 40, COLORS['enemy'])
        self.type = enemy_type
        self.speed = 2 if enemy_type == "patroller" else 3
        self.move_direction = 1  # 1 derecha, -1 izquierda
        self.move_counter = 0
        
        # Intentar cargar sprite según tipo
        sprite_name = f"enemy_{'red' if enemy_type == 'chaser' else 'blue'}.png"
        sprite_path = os.path.join("assets", "sprites", sprite_name)
        if os.path.exists(sprite_path):
            self.load_image(sprite_path)
    
    def update(self, player=None):
        """IA simple del enemigo"""
        if self.type == "patroller":
            # Patrulla izquierda-derecha
            self.move_counter += 1
            if self.move_counter > 60:
                self.move_direction *= -1
                self.move_counter = 0
            self.rect.x += self.speed * self.move_direction
            
        elif self.type == "chaser" and player:
            # Persigue al jugador
            if self.rect.x < player.rect.x:
                self.rect.x += self.speed
            else:
                self.rect.x -= self.speed
        
        # Limitar movimiento
        self.rect.x = max(0, min(self.rect.x, SCREEN_WIDTH - self.rect.width))

class Soul(GameEntity):
    """Alma para recolectar"""
    def __init__(self, x, y):
        super().__init__(x, y, 30, 30, COLORS['soul'])
        self.collected = False
        
        sprite_path = os.path.join("assets", "sprites", "soul.png")
        if os.path.exists(sprite_path):
            self.load_image(sprite_path)
    
    def collect(self, player):
        """El jugador recolecta esta alma"""
        if not self.collected and self.rect.colliderect(player.rect):
            self.collected = True
            player.score += 100
            return True
        return False

class Wall(GameEntity):
    """Pared o plataforma"""
    def __init__(self, x, y, width, height):
        super().__init__(x, y, width, height, COLORS['wall'])
        
        sprite_path = os.path.join("assets", "sprites", "wall.png")
        if os.path.exists(sprite_path):
            self.load_image(sprite_path)

# ========== SISTEMA DE SONIDO ==========
class SoundManager:
    """Manejador simple de sonidos"""
    def __init__(self):
        self.sounds = {}
        self.load_sounds()
    
    def load_sounds(self):
        """Carga todos los sonidos (si existen)"""
        sound_files = {
            'jump': 'jump.wav',
            'collect': 'collect.wav',
            'hurt': 'hurt.wav'
        }
        
        for name, filename in sound_files.items():
            path = os.path.join("assets", "sounds", filename)
            if os.path.exists(path):
                try:
                    self.sounds[name] = pygame.mixer.Sound(path)
                except:
                    print(f"⚠️ No se pudo cargar {filename}")
            else:
                print(f"⚠️ No se encontró {filename}")
    
    def play(self, name):
        """Reproduce un sonido"""
        if name in self.sounds:
            self.sounds[name].play()

# ========== NIVEL ==========
class Level:
    """Manejador del nivel actual"""
    def __init__(self, number):
        self.number = number
        self.walls = []
        self.enemies = []
        self.souls = []
        self.generate_level()
    
    def generate_level(self):
        """Genera un nivel simple"""
        # Plataformas básicas
        self.walls = [
            Wall(0, 500, 800, 100),  # Piso
            Wall(100, 400, 200, 20),
            Wall(400, 350, 150, 20),
            Wall(200, 250, 200, 20),
            Wall(500, 200, 150, 20)
        ]
        
        # Enemigos
        self.enemies = [
            Enemy(300, 450, "patroller"),
            Enemy(500, 300, "chaser")
        ]
        
        # Almas
        self.souls = [
            Soul(150, 350),
            Soul(450, 200),
            Soul(250, 200)
        ]
    
    def update(self, player):
        """Actualiza todos los elementos del nivel"""
        # Actualizar enemigos
        for enemy in self.enemies:
            enemy.update(player)
            
        # Recolectar almas
        for soul in self.souls[:]:  # Copia para modificar
            if soul.collect(player):
                self.souls.remove(soul)
                sound_manager.play('collect')
        
        # Colisiones jugador-enemigo
        for enemy in self.enemies:
            if player.rect.colliderect(enemy.rect):
                player.lives -= 1
                player.rect.x = 100  # Respawn
                player.rect.y = 100
                sound_manager.play('hurt')
                break
    
    def draw(self, surface):
        """Dibuja todos los elementos del nivel"""
        for wall in self.walls:
            wall.draw(surface)
        for enemy in self.enemies:
            enemy.draw(surface)
        for soul in self.souls:
            if not soul.collected:
                soul.draw(surface)

# ========== INTERFAZ DE USUARIO ==========
def draw_ui(surface, player, level):
    """Dibuja la interfaz (vidas, puntaje, etc.)"""
    font = pygame.font.Font(None, 36)
    
    # Vidas
    lives_text = font.render(f"Vidas: {player.lives}", True, COLORS['text'])
    surface.blit(lives_text, (10, 10))
    
    # Puntaje
    score_text = font.render(f"Puntaje: {player.score}", True, COLORS['text'])
    surface.blit(score_text, (10, 50))
    
    # Nivel
    level_text = font.render(f"Nivel: {level.number}", True, COLORS['text'])
    surface.blit(level_text, (10, 90))
    
    # Almas restantes
    souls_text = font.render(f"Almas: {len(level.souls)}", True, COLORS['text'])
    surface.blit(souls_text, (10, 130))
    
    # Instrucciones
    small_font = pygame.font.Font(None, 24)
    controls = small_font.render("Flechas: Moverse | Espacio: Saltar", True, COLORS['text'])
    surface.blit(controls, (SCREEN_WIDTH - 350, 10))

def show_game_over(surface, player_score):
    """Pantalla de Game Over"""
    overlay = pygame.Surface((SCREEN_WIDTH, SCREEN_HEIGHT))
    overlay.set_alpha(180)
    overlay.fill((0, 0, 0))
    surface.blit(overlay, (0, 0))
    
    font_large = pygame.font.Font(None, 72)
    font_medium = pygame.font.Font(None, 48)
    
    game_over = font_large.render("GAME OVER", True, (255, 50, 50))
    score_text = font_medium.render(f"Puntaje final: {player_score}", True, COLORS['text'])
    restart_text = font_medium.render("Presiona R para reiniciar", True, COLORS['text'])
    
    surface.blit(game_over, (SCREEN_WIDTH//2 - game_over.get_width()//2, 200))
    surface.blit(score_text, (SCREEN_WIDTH//2 - score_text.get_width()//2, 300))
    surface.blit(restart_text, (SCREEN_WIDTH//2 - restart_text.get_width()//2, 400))

def show_victory(surface, player_score):
    """Pantalla de Victoria"""
    overlay = pygame.Surface((SCREEN_WIDTH, SCREEN_HEIGHT))
    overlay.set_alpha(180)
    overlay.fill((0, 50, 0))
    surface.blit(overlay, (0, 0))
    
    font_large = pygame.font.Font(None, 72)
    font_medium = pygame.font.Font(None, 48)
    
    victory = font_large.render("¡VICTORIA!", True, (50, 255, 50))
    score_text = font_medium.render(f"Puntaje: {player_score}", True, COLORS['text'])
    restart_text = font_medium.render("Presiona R para jugar otra vez", True, COLORS['text'])
    
    surface.blit(victory, (SCREEN_WIDTH//2 - victory.get_width()//2, 200))
    surface.blit(score_text, (SCREEN_WIDTH//2 - score_text.get_width()//2, 300))
    surface.blit(restart_text, (SCREEN_WIDTH//2 - restart_text.get_width()//2, 400))

# ========== JUEGO PRINCIPAL ==========
class Game:
    """Clase principal del juego"""
    def __init__(self):
        self.screen = screen
        self.clock = clock
        self.running = True
        self.game_state = "playing"  # "playing", "game_over", "victory"
        self.player = None
        self.level = None
        self.sound_manager = None
        self.reset_game()
    
    def reset_game(self):
        """Reinicia el juego a estado inicial"""
        self.player = Player(100, 100)
        self.level = Level(1)
        self.sound_manager = SoundManager()
        self.game_state = "playing"
    
    def handle_events(self):
        """Maneja eventos del juego"""
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                self.running = False
            elif event.type == pygame.KEYDOWN:
                if event.key == pygame.K_ESCAPE:
                    self.running = False
                elif event.key == pygame.K_r and self.game_state != "playing":
                    self.reset_game()
                elif event.key == pygame.K_SPACE and self.game_state == "playing":
                    if self.player.on_ground:
                        self.sound_manager.play('jump')
    
    def update(self):
        """Actualiza lógica del juego"""
        if self.game_state == "playing":
            self.player.update(self.level.walls)
            self.level.update(self.player)
            
            # Verificar condiciones de fin
            if self.player.lives <= 0:
                self.game_state = "game_over"
            elif len(self.level.souls) == 0:
                self.game_state = "victory"
    
    def draw(self):
        """Dibuja todo en pantalla"""
        self.screen.fill(COLORS['background'])
        
        if self.game_state == "playing":
            self.level.draw(self.screen)
            self.player.draw(self.screen)
            draw_ui(self.screen, self.player, self.level)
        elif self.game_state == "game_over":
            self.level.draw(self.screen)
            self.player.draw(self.screen)
            show_game_over(self.screen, self.player.score)
        elif self.game_state == "victory":
            self.level.draw(self.screen)
            self.player.draw(self.screen)
            show_victory(self.screen, self.player.score)
    
    def run(self):
        """Bucle principal del juego"""
        while self.running:
            self.handle_events()
            self.update()
            self.draw()
            
            pygame.display.flip()
            self.clock.tick(60)

# ========== PUNTO DE ENTRADA ==========
if __name__ == "__main__":
    # Verificar si assets existen
    if not os.path.exists("assets"):
        print("⚠️ ADVERTENCIA: No se encontró la carpeta 'assets'")
        print("El juego funcionará con colores básicos")
        print("Para mejores gráficos, crea la carpeta assets/sprites/")
    
    # Crear y ejecutar juego
    game = Game()
    game.run()
    
    # Salir
    pygame.quit()
    sys.exit()
