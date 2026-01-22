"""
FishBot для Albion Online
Точная копия FishbotKEKW на Python с улучшенным GUI
"""

import time
import random
import threading
import tkinter as tk
from tkinter import ttk, messagebox
from PIL import ImageGrab
import pyautogui
from pynput import mouse, keyboard as kb
import json
import os

# Настройки по умолчанию
GREEN_BAR_COLOR = 0x437922
RED_BAR_COLOR = 0xd3420d
BLUE_BAR_COLOR = 0x2a5790

# Требуемое разрешение экрана
REQUIRED_WIDTH = 1920
REQUIRED_HEIGHT = 1080

# Координаты для разрешения 1920x1080 (не масштабируются!)
GREEN_BAR_POS = (990, 554)
BLUE_BAR_POS = (840, 588)
BAIT_CLICK_POS = (1590, 555)

# Файл для сохранения настроек
SETTINGS_FILE = "fishbot_settings.json"


def get_screen_size():
    """Получить размер экрана"""
    try:
        import win32api
        return win32api.GetSystemMetrics(0), win32api.GetSystemMetrics(1)
    except:
        # Fallback на pyautogui
        size = pyautogui.size()
        return size.width, size.height


def check_resolution():
    """Проверить, соответствует ли разрешение экрана требуемому"""
    screen_width, screen_height = get_screen_size()
    return screen_width == REQUIRED_WIDTH and screen_height == REQUIRED_HEIGHT

# Windows Audio API - точная копия VA.ahk
try:
    from pycaw.pycaw import AudioUtilities, IAudioMeterInformation
    from comtypes import CLSCTX_ALL
    PYCAW_AVAILABLE = True
except ImportError as e:
    PYCAW_AVAILABLE = False
    print("=" * 60)
    print("ОШИБКА: pycaw не установлен!")
    print("Аудио-детекция не будет работать без этой библиотеки.")
    print("=" * 60)
    print("Для установки выполните в командной строке:")
    print("  pip install pycaw comtypes")
    print("=" * 60)
    print(f"Детали ошибки: {e}")
    print("=" * 60)

class AudioMeter:
    """Класс для работы с Windows Audio Meter API - получаем аудио от Albion Online"""
    
    def __init__(self):
        self.audio_meter = None
        self.session = None
        self._init_audio_meter()
    
    def _find_albion_process(self):
        """Найти процесс Albion Online"""
        try:
            import psutil
            for proc in psutil.process_iter(['pid', 'name']):
                try:
                    name = proc.info['name'].lower()
                    # Ищем процессы Albion
                    if 'albion' in name or 'client.exe' in name or 'albionclient.exe' in name:
                        return proc.info['pid']
                except (psutil.NoSuchProcess, psutil.AccessDenied):
                    pass
            return None
        except Exception as e:
            print(f"Ошибка поиска процесса: {e}")
            return None
    
    def _init_audio_meter(self):
        """Инициализация аудио метра - правильный способ через pycaw"""
        if not PYCAW_AVAILABLE:
            print("\n" + "=" * 60)
            print("КРИТИЧЕСКАЯ ОШИБКА: pycaw не установлен!")
            print("Аудио-детекция поклевки НЕ БУДЕТ РАБОТАТЬ!")
            print("=" * 60)
            print("Для установки выполните в командной строке:")
            print("  pip install pycaw comtypes")
            print("=" * 60 + "\n")
            return
        
        try:
            # Получаем default audio endpoint (speakers)
            devices = AudioUtilities.GetSpeakers()
            print(f"Аудио устройство: {devices.FriendlyName}")
            
            # Правильный способ получения IAudioMeterInformation в pycaw
            # Используем _dev для доступа к интерфейсу устройства
            # IID_IAudioMeterInformation = "{C02216F6-8C67-4B5B-9D00-D008E73E0064}"
            interface = devices._dev.Activate(IAudioMeterInformation._iid_, CLSCTX_ALL, None)
            self.audio_meter = interface.QueryInterface(IAudioMeterInformation)
            print("Аудио метр успешно инициализирован!")
            
            # Тестовый вызов - делаем несколько попыток
            max_test_peak = 0.0
            for i in range(10):
                test_peak = self.audio_meter.GetPeakValue()
                if test_peak > max_test_peak:
                    max_test_peak = test_peak
                time.sleep(0.1)
            
            print(f"Тестовое значение аудио (макс за 10 попыток): {max_test_peak:.6f}")
            
            # Если значение всегда 0, выводим предупреждение
            if max_test_peak == 0.0:
                print("\n" + "!" * 60)
                print("ВНИМАНИЕ: Аудио значение всегда = 0!")
                print("Возможные причины:")
                print("1. Нет активного звука в системе")
                print("2. Звук идет через другое устройство")
                print("3. Нужно включить 'Stereo Mix' в настройках Windows")
                print("4. Проверьте настройки звука в игре:")
                print("   - Master Volume: 17%")
                print("   - Sound Effects: 30%")
                print("   - Music и Ambience: ВЫКЛЮЧЕНЫ")
                print("5. Убедитесь что громкость Albion на максимуме в Windows Audio Mixer")
                print("!" * 60 + "\n")
            
        except Exception as e:
            print(f"ОШИБКА инициализации аудио: {e}")
            import traceback
            traceback.print_exc()
            # Пробуем через прямой доступ к интерфейсу устройства
            try:
                print("Пробуем альтернативный метод через прямой доступ...")
                devices = AudioUtilities.GetSpeakers()
                # Получаем интерфейс через внутренний метод pycaw
                # В pycaw AudioDevice имеет свойство для доступа к интерфейсу
                if hasattr(devices, 'Activate'):
                    interface = devices.Activate(IAudioMeterInformation._iid_, CLSCTX_ALL, None)
                    self.audio_meter = interface.QueryInterface(IAudioMeterInformation)
                    print("Аудио метр инициализирован альтернативным методом!")
                else:
                    # Последняя попытка - через все сессии
                    print("Используем метод через активные сессии...")
                    sessions = AudioUtilities.GetAllSessions()
                    # Будем использовать общий endpoint через pycaw внутренние методы
                    # Но это сложнее, поэтому просто сообщаем об ошибке
                    raise Exception("Не удалось инициализировать аудио метр")
            except Exception as e2:
                print(f"Альтернативный метод тоже не сработал: {e2}")
                print("Проверьте настройки звука в Windows и в игре!")
                self.audio_meter = None
    
    def _try_alternative_method(self):
        """Альтернативный метод получения аудио - через все сессии"""
        try:
            from pycaw.pycaw import ISimpleAudioVolume
            sessions = AudioUtilities.GetAllSessions()
            print(f"Найдено аудио сессий: {len(sessions)}")
            
            for session in sessions:
                if session.Process:
                    name = session.Process.name().lower()
                    print(f"Сессия: {name} (PID: {session.Process.pid})")
                    if 'albion' in name or 'client' in name:
                        print(f"Найдена сессия Albion: {name}")
                        # Пробуем получить peak value через session
                        try:
                            # Используем общий meter но проверяем активность сессии
                            self.session = session
                            print("Сессия Albion сохранена для мониторинга")
                        except:
                            pass
        except Exception as e:
            print(f"Ошибка альтернативного метода: {e}")
    
    def get_peak_value(self):
        """Получить пиковое значение аудио - как VA_IAudioMeterInformation_GetPeakValue()"""
        if not self.audio_meter:
            return 0.0
        
        try:
            # Вызываем GetPeakValue - точная копия из AHK
            # В оригинале это работает потому что VA_GetAudioMeter() получает meter от default playback device
            # который показывает пиковое значение всех активных аудио сессий
            peak = self.audio_meter.GetPeakValue()
            
            # GetPeakValue возвращает нормализованное значение от 0.0 до 1.0
            # В оригинале порог 0.011 означает очень тихий звук
            # Если peak всегда 0, возможно:
            # 1. Нет активного звука
            # 2. Звук идет через другое устройство
            # 3. Нужно проверить настройки Windows Audio Mixer
            
            return peak
        except Exception as e:
            return 0.0


class FishBot:
    """Основной класс бота для рыбалки"""
    
    def __init__(self, gui):
        self.gui = gui
        self.running = False
        self.pulling = False
        self.audio_meter = AudioMeter()
        
        self.mode = 1  # 1, 2, или 3 точки
        self.spots = [(0, 0), (0, 0), (0, 0)]
        self.current_spot_index = 0
        
        # Точки патрулирования (для имитации передвижения игрока)
        self.patrol_points = []  # Список точек для патрулирования [(x, y), ...]
        self.patrol_enabled = False  # Включено ли патрулирование
        self.patrol_current_index = 0  # Текущая точка патрулирования
        self.patrol_cycle_count = 0  # Счетчик циклов до следующего патрулирования
        self.patrol_move_min = 1  # Минимум точек для перемещения за раз
        self.patrol_move_max = 3  # Максимум точек для перемещения за раз
        self.patrol_use_right_click = True  # Использовать ПКМ для перемещения
        
        # Разные места для заброса удочек
        self.cast_spots = []  # Список точек для заброса [(x, y), ...]
        self.cast_spot_current = 0  # Текущая точка заброса
        
        self.loop_count = 0
        self.mode_count = 0
        
        # Получаем размер экрана
        self.screen_width, self.screen_height = get_screen_size()
        print(f"Разрешение экрана: {self.screen_width}x{self.screen_height}")
        
        # Проверяем разрешение
        if not check_resolution():
            print(f"⚠️ ВНИМАНИЕ: Требуется разрешение {REQUIRED_WIDTH}x{REQUIRED_HEIGHT}")
            print(f"   Текущее разрешение: {self.screen_width}x{self.screen_height}")
            print(f"   Координаты могут работать некорректно!")
        
        # Настройки из GUI
        self.green_bar_color = GREEN_BAR_COLOR
        self.blue_bar_color = BLUE_BAR_COLOR
        
        # Используем координаты по умолчанию для 1920x1080 (не масштабируются!)
        self.green_bar_pos = GREEN_BAR_POS
        self.blue_bar_pos = BLUE_BAR_POS
        self.bait_click_pos = BAIT_CLICK_POS
        
        print(f"Координаты (для {REQUIRED_WIDTH}x{REQUIRED_HEIGHT}):")
        print(f"  Зеленая полоса: {self.green_bar_pos}")
        print(f"  Синяя полоса: {self.blue_bar_pos}")
        print(f"  Приманка: {self.bait_click_pos}")
        
        # Настройки задержек (используются для силы заброса)
        self.click_duration_min = 850
        self.click_duration_max = 1050
        self.wait_after_click = 2000
        self.pull_check_interval = 100
        self.bait_interval = 12
        self.delay_between_cycles_min = 4500
        self.delay_between_cycles_max = 6000
        
        # Настройки аудио (из оригинального AHK скрипта)
        self.audio_threshold = 0.011  # Порог из оригинального скрипта (строка 70: if peakValue > 0.011)
        self.audio_wait_max = 300000  # Максимум итераций ожидания поклевки (строка 67: if k > 300000)
        self.audio_wait_min = 100000  # Минимум итераций ожидания поклевки (для рандомизации)
        
        # Настройки силы заброса удочки (рандомизация)
        self.cast_power_min = 850  # Минимальная длительность клика (мс)
        self.cast_power_max = 1050  # Максимальная длительность клика (мс)
        
        # Настройки перемещения между точками рыбалки
        self.move_between_spots = True  # Включить перемещение между точками
        self.move_delay_min = 2000  # Минимальная задержка перед перемещением (мс)
        self.move_delay_max = 4000  # Максимальная задержка перед перемещением (мс)
        self.move_walk_time = 1500  # Время ходьбы до точки (мс)
        
        # Настройки патрулирования (авто-передвижение)
        self.patrol_interval = 10  # Патрулировать каждые N циклов рыбалки
        self.patrol_delay_min = 3000  # Минимальная задержка перед началом патрулирования (мс)
        self.patrol_delay_max = 6000  # Максимальная задержка перед началом патрулирования (мс)
        self.patrol_walk_time_min = 2000  # Минимальное время ходьбы до точки (мс)
        self.patrol_walk_time_max = 4000  # Максимальное время ходьбы до точки (мс)
        self.patrol_stop_chance = 0.3  # Вероятность остановки на точке (30%)
        self.patrol_stop_time_min = 2000  # Минимальное время остановки (мс)
        self.patrol_stop_time_max = 5000  # Максимальное время остановки (мс)
        self.patrol_random_offset = 50  # Случайное отклонение от точки (пиксели)
        
        pyautogui.FAILSAFE = True
        pyautogui.PAUSE = 0.1
    
    def update_settings(self):
        """Обновить настройки из GUI"""
        try:
            # Обновляем размер экрана (на случай изменения)
            self.screen_width, self.screen_height = get_screen_size()
            
            self.green_bar_color = int(self.gui.green_color_var.get(), 16)
            self.blue_bar_color = int(self.gui.blue_color_var.get(), 16)
            
            # Координаты фиксированные (как в оригинальном AHK скрипте)
            self.green_bar_pos = GREEN_BAR_POS
            self.blue_bar_pos = BLUE_BAR_POS
            self.bait_click_pos = BAIT_CLICK_POS
            
            self.click_duration_min = int(self.gui.click_duration_min_var.get())
            self.click_duration_max = int(self.gui.click_duration_max_var.get())
            self.wait_after_click = int(self.gui.wait_after_click_var.get())
            self.bait_interval = int(self.gui.bait_interval_var.get())
            self.delay_between_cycles_min = int(self.gui.delay_min_var.get())
            self.delay_between_cycles_max = int(self.gui.delay_max_var.get())
            self.audio_threshold = float(self.gui.audio_threshold_var.get())
            
            # Обновляем лимит итераций ожидания поклевки
            if hasattr(self.gui, 'audio_wait_max_var'):
                self.audio_wait_max = int(self.gui.audio_wait_max_var.get())
            
            # Обновляем настройки патрулирования
            if hasattr(self.gui, 'patrol_interval_var'):
                self.patrol_interval = int(self.gui.patrol_interval_var.get())
            if hasattr(self.gui, 'patrol_delay_min_var'):
                self.patrol_delay_min = int(self.gui.patrol_delay_min_var.get())
            if hasattr(self.gui, 'patrol_delay_max_var'):
                self.patrol_delay_max = int(self.gui.patrol_delay_max_var.get())
            if hasattr(self.gui, 'patrol_walk_time_min_var'):
                self.patrol_walk_time_min = int(self.gui.patrol_walk_time_min_var.get())
            if hasattr(self.gui, 'patrol_walk_time_max_var'):
                self.patrol_walk_time_max = int(self.gui.patrol_walk_time_max_var.get())
            if hasattr(self.gui, 'patrol_random_offset_var'):
                self.patrol_random_offset = int(self.gui.patrol_random_offset_var.get())
            if hasattr(self.gui, 'patrol_move_min_var'):
                self.patrol_move_min = int(self.gui.patrol_move_min_var.get())
            if hasattr(self.gui, 'patrol_move_max_var'):
                self.patrol_move_max = int(self.gui.patrol_move_max_var.get())
            if hasattr(self.gui, 'patrol_use_right_click_var'):
                self.patrol_use_right_click = self.gui.patrol_use_right_click_var.get()
        except Exception as e:
            print(f"Ошибка обновления настроек: {e}")
            import traceback
            traceback.print_exc()
    
    def get_pixel_color(self, x, y):
        """Получить цвет пикселя на экране - как PixelGetColor в AHK"""
        try:
            # Используем более быстрый метод через Windows API (как в AHK)
            try:
                import win32gui
                hdc = win32gui.GetDC(0)
                try:
                    color = win32gui.GetPixel(hdc, x, y)
                    # Windows возвращает BGR, конвертируем в RGB (как в AHK)
                    r = color & 0xFF
                    g = (color >> 8) & 0xFF
                    b = (color >> 16) & 0xFF
                    # Возвращаем как RGB hex (0xRRGGBB)
                    return (r << 16) | (g << 8) | b
                finally:
                    win32gui.ReleaseDC(0, hdc)
            except ImportError:
                # Fallback на PIL если win32gui недоступен
                screenshot = ImageGrab.grab(bbox=(x, y, x+1, y+1))
                pixel = screenshot.getpixel((0, 0))
                # Конвертируем RGB в hex (0xRRGGBB)
                color = (pixel[0] << 16) | (pixel[1] << 8) | pixel[2]
                return color
        except Exception as e:
            return 0
    
    def pixel_search(self, x1, y1, x2, y2, target_color, variation=50, mode="RGB"):
        """
        Точная копия PixelSearch из AutoHotkey
        Возвращает True если цвет найден (ErrorLevel = 0), False если не найден
        """
        try:
            # Получаем цвет пикселя (AHK проверяет один пиксель если координаты одинаковые)
            if x1 == x2 and y1 == y2:
                pixel_color = self.get_pixel_color(x1, y1)
            else:
                # Если область, проверяем первый пиксель (как в AHK)
                pixel_color = self.get_pixel_color(x1, y1)
            
            # Проверяем совпадение с допуском
            r1 = (pixel_color >> 16) & 0xFF
            g1 = (pixel_color >> 8) & 0xFF
            b1 = pixel_color & 0xFF
            
            r2 = (target_color >> 16) & 0xFF
            g2 = (target_color >> 8) & 0xFF
            b2 = target_color & 0xFF
            
            # Проверка с допуском (variation)
            match = (abs(r1 - r2) <= variation and 
                    abs(g1 - g2) <= variation and 
                    abs(b1 - b2) <= variation)
            
            return match  # True = цвет найден (ErrorLevel = 0), False = не найден
        except:
            return False
    
    def wait_for_bite(self):
        """Ожидание поклевки по аудио - точная копия из AHK (строки 63-76)"""
        k = 0
        last_peak = 0.0
        max_peak_seen = 0.0
        
        # Точная копия цикла из AHK - без задержек для максимальной скорости
        # В оригинале: Loop { k++; if k > 300000 break; VA_IAudioMeterInformation_GetPeakValue(...); if peakValue > 0.011 { break } }
        while k < self.audio_wait_max:
            k += 1
            try:
                peak_value = self.audio_meter.get_peak_value()
                
                # Отслеживаем максимальное значение для отладки
                if peak_value > max_peak_seen:
                    max_peak_seen = peak_value
                
                # Выводим редко для отладки (чтобы не замедлять)
                if k % 10000 == 0:
                    print(f"Аудио: {peak_value:.6f} (порог: {self.audio_threshold}, макс: {max_peak_seen:.6f})")
                    last_peak = peak_value
                
                # Проверяем порог - точная копия из AHK (строка 70: if peakValue > 0.011)
                if peak_value > self.audio_threshold:
                    print(f"ПОКЛЕВКА обнаружена! Пик: {peak_value:.6f}, итерация: {k}")
                    # Случайная задержка перед кликом (0-450 мс) - как в оригинале (строки 72-73)
                    time.sleep(random.uniform(0, 0.45))
                    return True
            except Exception as e:
                # Выводим ошибки редко, чтобы не замедлять
                if k % 10000 == 0:
                    print(f"Ошибка чтения аудио: {e}")
            
            # В оригинале AHK нет задержек в цикле - максимальная скорость проверки
            # Python все равно будет медленнее из-за интерпретации, но не добавляем искусственных задержек
        
        print(f"Таймаут ожидания поклевки. Последний пик: {last_peak:.6f}, Макс: {max_peak_seen:.6f}, итераций: {k}")
        if max_peak_seen == 0.0:
            print("ВНИМАНИЕ: Аудио всегда было 0! Проверьте настройки звука!")
        return False
    
    def check_if_pulling(self):
        """
        Проверка, нужно ли продолжать тянуть - точная копия из AHK
        PixelSearch Px, Py, 840, 588, 840, 588, %blueBarColor%, 30, RGB
        if ErrorLevel -> pulling = 0 (цвет не найден, значит не тянем)
        """
        # Если цвет НЕ найден (ErrorLevel != 0), значит не тянем
        color_found = self.pixel_search(
            self.blue_bar_pos[0], self.blue_bar_pos[1],
            self.blue_bar_pos[0], self.blue_bar_pos[1],
            self.blue_bar_color, variation=30
        )
        return color_found  # True = цвет найден = продолжаем тянуть
    
    def move_to_spot(self, target_spot):
        """Переместиться к указанной точке для имитации реального человека"""
        if not self.move_between_spots or target_spot == (0, 0):
            return
        
        try:
            # Добавляем случайную задержку перед перемещением
            delay = random.uniform(self.move_delay_min / 1000.0, self.move_delay_max / 1000.0)
            time.sleep(delay)
            
            # Добавляем небольшую случайность к целевой точке
            rand_x = target_spot[0] + random.randint(-30, 30)
            rand_y = target_spot[1] + random.randint(-30, 30)
            
            # Кликаем на точку для перемещения (как реальный человек)
            pyautogui.click(rand_x, rand_y)
            
            # Ждем пока персонаж дойдет до точки
            walk_time = random.uniform(self.move_walk_time / 1000.0, 
                                      (self.move_walk_time + 500) / 1000.0)
            time.sleep(walk_time)
            
            # Останавливаем персонажа (на случай если он продолжает идти)
            pyautogui.press('s')
            time.sleep(0.2)
            
            print(f"Переместились к точке: ({rand_x}, {rand_y})")
        except Exception as e:
            print(f"Ошибка перемещения к точке: {e}")
    
    def patrol_move(self, target_point):
        """Переместиться к точке патрулирования с имитацией поведения игрока"""
        if target_point == (0, 0):
            return
        
        try:
            # Добавляем случайное отклонение от точки
            offset_x = random.randint(-self.patrol_random_offset, self.patrol_random_offset)
            offset_y = random.randint(-self.patrol_random_offset, self.patrol_random_offset)
            target_x = target_point[0] + offset_x
            target_y = target_point[1] + offset_y
            
            # Кликаем на точку для перемещения
            pyautogui.click(target_x, target_y)
            
            # Случайное время ходьбы (имитация разной скорости)
            walk_time = random.uniform(self.patrol_walk_time_min / 1000.0,
                                      self.patrol_walk_time_max / 1000.0)
            time.sleep(walk_time)
            
            # Останавливаем персонажа
            pyautogui.press('s')
            time.sleep(0.3)
            
            # Иногда останавливаемся на точке (имитация осмотра)
            if random.random() < self.patrol_stop_chance:
                stop_time = random.uniform(self.patrol_stop_time_min / 1000.0,
                                          self.patrol_stop_time_max / 1000.0)
                # Иногда поворачиваем камеру (имитация осмотра)
                if random.random() < 0.5:
                    # Небольшое движение мыши для поворота камеры
                    current_x, current_y = pyautogui.position()
                    pyautogui.moveRel(random.randint(-100, 100), random.randint(-50, 50), 
                                     duration=random.uniform(0.5, 1.5))
                    time.sleep(0.2)
                    pyautogui.moveTo(current_x, current_y)
                
                time.sleep(stop_time)
                print(f"Остановились на точке патрулирования: ({target_x}, {target_y})")
            
            print(f"Патрулирование: переместились к точке ({target_x}, {target_y})")
        except Exception as e:
            print(f"Ошибка патрулирования: {e}")
    
    def do_patrol(self):
        """Выполнить один цикл патрулирования между точками"""
        if not self.patrol_enabled or len(self.patrol_points) < 2:
            return
        
        if not self.running:
            return
        
        print(f"Начинаем патрулирование (цикл {self.patrol_cycle_count})...")
        
        # Случайная задержка перед началом патрулирования
        delay = random.uniform(self.patrol_delay_min / 1000.0, 
                              self.patrol_delay_max / 1000.0)
        time.sleep(delay)
        
        # Определяем сколько точек пройти (от min до max)
        points_to_move = random.randint(self.patrol_move_min, 
                                       min(self.patrol_move_max, len(self.patrol_points)))
        
        # Перемещаемся по цепочке точек
        for i in range(points_to_move):
            if not self.running:
                break
            
            target_point = self.patrol_points[self.patrol_current_index]
            self.patrol_move(target_point)
            
            # Переходим к следующей точке (циклично)
            self.patrol_current_index = (self.patrol_current_index + 1) % len(self.patrol_points)
            
            # Небольшая задержка между точками в цепочке
            if i < points_to_move - 1:
                time.sleep(random.uniform(0.5, 1.5))
        
        # Сбрасываем счетчик циклов
        self.patrol_cycle_count = 0
        
        print(f"Патрулирование завершено. Пройдено точек: {points_to_move}, следующая точка: {self.patrol_current_index + 1}")
    
    def use_fish_bait(self):
        """Использовать рыболовную приманку"""
        try:
            # Сохраняем позицию мыши
            xpos, ypos = pyautogui.position()
            
            time.sleep(0.2)
            pyautogui.press('1')  # Нажимаем 1 для приманки
            time.sleep(1.4)
            pyautogui.press('i')  # Открываем инвентарь
            time.sleep(0.2)
            pyautogui.rightClick(self.bait_click_pos[0], self.bait_click_pos[1])
            time.sleep(0.2)
            pyautogui.press('i')  # Закрываем инвентарь
            time.sleep(0.2)
            pyautogui.moveTo(xpos, ypos)  # Возвращаем мышь
        except Exception as e:
            print(f"Ошибка использования приманки: {e}")
    
    def fishing_cycle(self):
        """Один цикл рыбалки"""
        if not self.running:
            return
        
        # Получаем текущую точку
        if self.mode == 1:
            current_spot = self.spots[0]
        elif self.mode == 2:
            if self.mode_count == 0:
                # Первый цикл - перемещаемся к первой точке
                current_spot = self.spots[0]
                self.move_to_spot(current_spot)
            elif self.mode_count == 4:
                # Переключаемся на вторую точку
                current_spot = self.spots[1]
                self.move_to_spot(current_spot)
            elif self.mode_count == 8:
                # Возвращаемся к первой точке
                current_spot = self.spots[0]
                self.mode_count = 0
                self.move_to_spot(current_spot)
            else:
                current_spot = self.spots[0]
        else:  # mode == 3
            if self.mode_count == 0:
                # Первый цикл - перемещаемся к первой точке
                current_spot = self.spots[0]
                self.move_to_spot(current_spot)
            elif self.mode_count == 4:
                # Переключаемся на вторую точку
                current_spot = self.spots[1]
                self.move_to_spot(current_spot)
            elif self.mode_count == 8:
                # Переключаемся на третью точку
                current_spot = self.spots[2]
                self.move_to_spot(current_spot)
            elif self.mode_count == 12:
                # Возвращаемся к первой точке
                current_spot = self.spots[0]
                self.mode_count = 0
                self.move_to_spot(current_spot)
            else:
                current_spot = self.spots[0]
        
        # Выбираем точку заброса (если настроены разные места)
        if len(self.cast_spots) > 0:
            cast_spot = self.cast_spots[self.cast_spot_current]
            self.cast_spot_current = (self.cast_spot_current + 1) % len(self.cast_spots)
            rand_x = cast_spot[0] + random.randint(-20, 20)
            rand_y = cast_spot[1] + random.randint(-20, 20)
        else:
            # Используем текущую точку рыбалки
            rand_x = current_spot[0] + random.randint(-20, 20)
            rand_y = current_spot[1] + random.randint(-20, 20)
        
        # Клик с рандомизацией силы заброса
        power_duration = random.uniform(self.cast_power_min / 1000.0, 
                                       self.cast_power_max / 1000.0)
        pyautogui.mouseDown(rand_x, rand_y)
        time.sleep(power_duration)
        pyautogui.mouseUp()
        
        time.sleep(self.wait_after_click / 1000.0)
        
        # Ожидание поклевки
        if not self.wait_for_bite():
            return
        
        # Клик для подсечки
        pyautogui.click()
        
        # Sleep required for the correct behave of the exit loop checker, keep over 0.4s
        time.sleep(0.3)  # Sleep 300
        
        # Проверка на подсечку - точная копия из AHK
        self.pulling = True
        
        # SetTimer, checkIfPulling, 100 - проверка каждые 100мс
        def check_pulling_thread():
            while self.pulling and self.running:
                # checkIfPulling: PixelSearch Px, Py, 840, 588, 840, 588, %blueBarColor%, 30, RGB
                # if ErrorLevel -> pulling = 0
                if not self.check_if_pulling():
                    self.pulling = False
                    break
                time.sleep(self.pull_check_interval / 1000.0)  # 100мс
        
        check_thread = threading.Thread(target=check_pulling_thread, daemon=True)
        check_thread.start()
        
        time.sleep(0.2)  # Sleep 200
        
        # Держим кнопку мыши пока тянем - точная копия из AHK
        while self.pulling and self.running:
            if not self.pulling:
                break
            
            pyautogui.mouseDown()
            
            # Проверяем зеленую полосу - точная копия из AHK
            # Loop: PixelSearch Px, Py, 990, 554, 990, 554, %greenBarColor%, 50, RGB
            # if ErrorLevel -> break (цвет не найден, выходим из цикла)
            while self.pulling and self.running:
                if not self.pulling:
                    break
                
                # Если цвет НЕ найден (ErrorLevel != 0), выходим
                color_found = self.pixel_search(
                    self.green_bar_pos[0], self.green_bar_pos[1],
                    self.green_bar_pos[0], self.green_bar_pos[1],
                    self.green_bar_color, variation=50
                )
                if not color_found:  # ErrorLevel != 0
                    break
            
            pyautogui.mouseUp()
            time.sleep(0.1)  # Sleep 100
        
        # SetTimer, checkIfPulling, Delete - останавливаем проверку
        
        # Использование приманки
        if self.loop_count == self.bait_interval:
            self.use_fish_bait()
            self.loop_count = 0
        else:
            self.loop_count += 1
        
        self.mode_count += 1
        self.patrol_cycle_count += 1
        
        # Проверяем, нужно ли выполнить патрулирование
        if self.patrol_enabled and len(self.patrol_points) >= 2:
            if self.patrol_cycle_count >= self.patrol_interval:
                self.do_patrol()
        
        # Задержка перед следующим циклом
        delay = random.uniform(self.delay_between_cycles_min / 1000.0,
                              self.delay_between_cycles_max / 1000.0)
        time.sleep(delay)
    
    def start_fishing(self):
        """Запуск рыбалки"""
        if not self.running:
            self.running = True
            self.pulling = False
            self.loop_count = 0
            self.mode_count = 0
            self.patrol_cycle_count = 0
            self.patrol_current_index = 0
            
            # Проверяем, что точки выбраны
            if self.mode == 1 and self.spots[0] == (0, 0):
                messagebox.showerror("Ошибка", "Выберите точку для рыбалки!")
                self.running = False
                return
            
            if self.mode == 2 and (self.spots[0] == (0, 0) or self.spots[1] == (0, 0)):
                messagebox.showerror("Ошибка", "Выберите обе точки для рыбалки!")
                self.running = False
                return
            
            if self.mode == 3 and (self.spots[0] == (0, 0) or self.spots[1] == (0, 0) or self.spots[2] == (0, 0)):
                messagebox.showerror("Ошибка", "Выберите все три точки для рыбалки!")
                self.running = False
                return
            
            # Запускаем цикл в отдельном потоке
            def fishing_thread():
                while self.running:
                    try:
                        self.fishing_cycle()
                    except Exception as e:
                        print(f"Ошибка в цикле рыбалки: {e}")
                        time.sleep(1)
            
            thread = threading.Thread(target=fishing_thread, daemon=True)
            thread.start()
    
    def stop_fishing(self):
        """Остановка рыбалки"""
        self.running = False
        self.pulling = False
    
    def set_mode(self, mode):
        """Установить режим (1, 2 или 3 точки)"""
        self.mode = mode
    
    def set_spot(self, index, x, y):
        """Установить точку рыбалки"""
        if 0 <= index < 3:
            self.spots[index] = (x, y)
            # Автоматически сохраняем настройки при изменении точек
            if hasattr(self, 'gui') and self.gui:
                try:
                    self.gui.save_settings()
                except:
                    pass


class FishBotGUI:
    """GUI интерфейс для бота"""
    
    def __init__(self):
        self.root = tk.Tk()
        self.root.title("FishBot для Albion Online")
        self.root.geometry("600x800")
        self.root.resizable(True, True)
        
        # Создаем основной контейнер с прокруткой
        main_container = tk.Frame(self.root)
        main_container.pack(fill=tk.BOTH, expand=True)
        
        # Создаем canvas и scrollbar
        canvas = tk.Canvas(main_container)
        scrollbar = ttk.Scrollbar(main_container, orient="vertical", command=canvas.yview)
        self.scrollable_frame = tk.Frame(canvas)
        
        self.scrollable_frame.bind(
            "<Configure>",
            lambda e: canvas.configure(scrollregion=canvas.bbox("all"))
        )
        
        canvas.create_window((0, 0), window=self.scrollable_frame, anchor="nw")
        canvas.configure(yscrollcommand=scrollbar.set)
        
        canvas.pack(side="left", fill="both", expand=True)
        scrollbar.pack(side="right", fill="y")
        
        # Привязываем прокрутку колесом мыши
        def _on_mousewheel(event):
            canvas.yview_scroll(int(-1*(event.delta/120)), "units")
        canvas.bind_all("<MouseWheel>", _on_mousewheel)
        
        self.bot = FishBot(self)
        self.selecting_spot = False
        self.current_spot_index = 0
        self.current_mode = 1
        self.marker_windows = []  # Список окон-маркеров
        
        # Получаем текущее разрешение
        screen_width, screen_height = get_screen_size()
        
        print(f"[GUI] Разрешение экрана: {screen_width}x{screen_height}")
        print(f"[GUI] Требуемое разрешение: {REQUIRED_WIDTH}x{REQUIRED_HEIGHT}")
        if not check_resolution():
            print(f"[GUI] ⚠️ ВНИМАНИЕ: Разрешение не соответствует требуемому!")
        print(f"[GUI] Координаты по умолчанию (для {REQUIRED_WIDTH}x{REQUIRED_HEIGHT}):")
        print(f"  Зеленая: {GREEN_BAR_POS}")
        print(f"  Синяя: {BLUE_BAR_POS}")
        print(f"  Приманка: {BAIT_CLICK_POS}")
        
        # Переменные для настроек (значения по умолчанию)
        self.green_color_var = tk.StringVar(value=hex(GREEN_BAR_COLOR)[2:])
        self.blue_color_var = tk.StringVar(value=hex(BLUE_BAR_COLOR)[2:])
        self.green_pos_var = tk.StringVar(value=f"{GREEN_BAR_POS[0]},{GREEN_BAR_POS[1]}")
        self.blue_pos_var = tk.StringVar(value=f"{BLUE_BAR_POS[0]},{BLUE_BAR_POS[1]}")
        self.bait_pos_var = tk.StringVar(value=f"{BAIT_CLICK_POS[0]},{BAIT_CLICK_POS[1]}")
        
        # Информация о разрешении
        self.screen_size_var = tk.StringVar(value=f"{screen_width}x{screen_height}")
        
        self.click_duration_min_var = tk.StringVar(value="850")
        self.click_duration_max_var = tk.StringVar(value="1050")
        self.wait_after_click_var = tk.StringVar(value="2000")
        self.bait_interval_var = tk.StringVar(value="12")
        self.delay_min_var = tk.StringVar(value="4500")
        self.delay_max_var = tk.StringVar(value="6000")
        self.audio_threshold_var = tk.StringVar(value="0.011")
        self.audio_wait_max_var = tk.StringVar(value="300000")
        
        self.status_var = tk.StringVar(value="Готов к работе")
        self.running = False
        
        # Загружаем сохраненные настройки
        self.load_settings()
        
        self.create_widgets()
        self.setup_mouse_listener()
        
        # Обновляем отображение точек после создания виджетов
        if hasattr(self, 'spots_labels'):
            for i in range(3):
                if self.bot.spots[i] != (0, 0):
                    self.spots_labels[i].config(
                        text=f"Точка {i+1}: ({self.bot.spots[i][0]}, {self.bot.spots[i][1]})"
                    )
        
        # Автоматически применяем настройки при запуске
        self.bot.update_settings()
        print("[GUI] Настройки автоматически применены при запуске")
    
    def create_widgets(self):
        """Создание виджетов интерфейса"""
        # Используем scrollable_frame вместо root для всех виджетов
        parent = self.scrollable_frame
        
        # Заголовок
        title_label = tk.Label(parent, text="FishBot для Albion Online", 
                              font=("Arial", 16, "bold"))
        title_label.pack(pady=10)
        
        # Статус и разрешение экрана
        status_frame = tk.Frame(parent)
        status_frame.pack(pady=5)
        tk.Label(status_frame, text="Текущее разрешение:", font=("Arial", 9)).pack(side=tk.LEFT)
        screen_label = tk.Label(status_frame, textvariable=self.screen_size_var, 
                               font=("Arial", 9, "bold"), fg="blue")
        screen_label.pack(side=tk.LEFT, padx=5)
        
        # Проверка разрешения
        resolution_ok = check_resolution()
        resolution_status = tk.Label(status_frame, 
                                    text=f"| Требуется: {REQUIRED_WIDTH}x{REQUIRED_HEIGHT}", 
                                    font=("Arial", 9),
                                    fg="green" if resolution_ok else "red")
        resolution_status.pack(side=tk.LEFT, padx=5)
        
        if not resolution_ok:
            warning_label = tk.Label(status_frame, text="⚠️", 
                                     font=("Arial", 12, "bold"), fg="red")
            warning_label.pack(side=tk.LEFT, padx=2)
        
        tk.Label(status_frame, text="| Статус:", font=("Arial", 10)).pack(side=tk.LEFT, padx=5)
        status_label = tk.Label(status_frame, textvariable=self.status_var, 
                               font=("Arial", 10, "bold"), fg="green")
        status_label.pack(side=tk.LEFT, padx=5)
        
        # Информация о разрешении
        info_frame = tk.Frame(parent)
        info_frame.pack(pady=5, padx=10, fill=tk.X)
        info_text = f"⚠️ Координаты настроены для разрешения {REQUIRED_WIDTH}x{REQUIRED_HEIGHT}. Установите это разрешение в игре!"
        info_label = tk.Label(info_frame, text=info_text,
                             font=("Arial", 9), fg="orange", justify=tk.LEFT, wraplength=580)
        info_label.pack(side=tk.LEFT)
        
        
        # Выбор режима
        mode_frame = tk.LabelFrame(parent, text="Режим рыбалки", padx=10, pady=10)
        mode_frame.pack(pady=10, padx=10, fill=tk.X)
        
        tk.Button(mode_frame, text="1 точка", command=lambda: self.select_mode(1),
                 width=15).pack(side=tk.LEFT, padx=5)
        tk.Button(mode_frame, text="2 точки", command=lambda: self.select_mode(2),
                 width=15).pack(side=tk.LEFT, padx=5)
        tk.Button(mode_frame, text="3 точки", command=lambda: self.select_mode(3),
                 width=15).pack(side=tk.LEFT, padx=5)
        
        # Выбранные точки
        spots_frame = tk.LabelFrame(parent, text="Выбранные точки рыбалки", padx=10, pady=10)
        spots_frame.pack(pady=10, padx=10, fill=tk.X)
        
        self.spots_labels = []
        for i in range(3):
            label = tk.Label(spots_frame, text=f"Точка {i+1}: Не выбрана", 
                           anchor=tk.W)
            label.pack(fill=tk.X, pady=2)
            self.spots_labels.append(label)
        
        # Авто-передвижение (Патрулирование)
        patrol_frame = tk.LabelFrame(parent, text="Авто-передвижение (Патрулирование)", padx=10, pady=10)
        patrol_frame.pack(pady=10, padx=10, fill=tk.X)
        
        # Включение патрулирования
        patrol_enable_frame = tk.Frame(patrol_frame)
        patrol_enable_frame.pack(fill=tk.X, pady=5)
        self.patrol_enabled_var = tk.BooleanVar(value=False)
        tk.Checkbutton(patrol_enable_frame, text="Включить авто-передвижение", 
                      variable=self.patrol_enabled_var,
                      command=self.toggle_patrol).pack(side=tk.LEFT)
        
        # Статус добавления точек
        self.patrol_status_var = tk.StringVar(value="Готов к добавлению точек")
        patrol_status_label = tk.Label(patrol_frame, textvariable=self.patrol_status_var,
                                      font=("Arial", 9), fg="blue")
        patrol_status_label.pack(pady=5)
        
        # Кнопки управления точками патрулирования
        patrol_buttons_frame = tk.Frame(patrol_frame)
        patrol_buttons_frame.pack(fill=tk.X, pady=5)
        tk.Button(patrol_buttons_frame, text="➕ Добавить точку", 
                 command=self.add_patrol_point,
                 bg="lightgreen", width=18, font=("Arial", 9, "bold")).pack(side=tk.LEFT, padx=5)
        tk.Button(patrol_buttons_frame, text="🗑️ Очистить все", 
                 command=self.clear_patrol_points,
                 bg="lightcoral", width=15).pack(side=tk.LEFT, padx=5)
        tk.Button(patrol_buttons_frame, text="👁️ Показать все", 
                 command=self.show_all_patrol_points,
                 bg="lightcyan", width=15).pack(side=tk.LEFT, padx=5)
        
        # Список точек патрулирования
        patrol_list_frame = tk.Frame(patrol_frame)
        patrol_list_frame.pack(fill=tk.X, pady=5)
        
        list_header_frame = tk.Frame(patrol_list_frame)
        list_header_frame.pack(fill=tk.X)
        tk.Label(list_header_frame, text="Точки патрулирования:", 
                font=("Arial", 9, "bold")).pack(side=tk.LEFT)
        self.patrol_count_var = tk.StringVar(value="(0 точек)")
        tk.Label(list_header_frame, textvariable=self.patrol_count_var,
                font=("Arial", 9), fg="gray").pack(side=tk.LEFT, padx=5)
        
        self.patrol_listbox = tk.Listbox(patrol_list_frame, height=5, font=("Courier", 9))
        self.patrol_listbox.pack(fill=tk.X, pady=5)
        
        # Кнопки управления выбранной точкой
        patrol_item_buttons = tk.Frame(patrol_list_frame)
        patrol_item_buttons.pack(fill=tk.X, pady=2)
        tk.Button(patrol_item_buttons, text="✏️ Редактировать", 
                 command=self.edit_selected_patrol_point,
                 bg="lightblue", width=15).pack(side=tk.LEFT, padx=2)
        tk.Button(patrol_item_buttons, text="👁️ Показать", 
                 command=self.show_selected_patrol_point,
                 bg="lightyellow", width=12).pack(side=tk.LEFT, padx=2)
        tk.Button(patrol_item_buttons, text="⬆️ Вверх", 
                 command=self.move_patrol_point_up,
                 bg="lightgray", width=10).pack(side=tk.LEFT, padx=2)
        tk.Button(patrol_item_buttons, text="⬇️ Вниз", 
                 command=self.move_patrol_point_down,
                 bg="lightgray", width=10).pack(side=tk.LEFT, padx=2)
        tk.Button(patrol_item_buttons, text="🗑️ Удалить", 
                 command=self.remove_selected_patrol_point,
                 bg="lightcoral", width=12).pack(side=tk.LEFT, padx=2)
        
        # Информация о патрулировании
        patrol_info = tk.Label(patrol_frame, 
                              text="💡 Инструкция: Нажмите 'Добавить точку', затем кликните ЛКМ на экране.\n"
                                   "Бот переместит персонажа ПКМ на эту точку и запомнит её.\n"
                                   "Минимум 2 точки для работы. Бот будет ходить между точками по очереди.",
                              font=("Arial", 8), fg="darkgreen", justify=tk.LEFT, wraplength=500)
        patrol_info.pack(pady=5)
        
        # Управление
        control_frame = tk.Frame(parent)
        control_frame.pack(pady=10)
        
        self.start_button = tk.Button(control_frame, text="Начать рыбалку", 
                                     command=self.start_fishing,
                                     bg="green", fg="white", font=("Arial", 12, "bold"),
                                     width=20, height=2)
        self.start_button.pack(side=tk.LEFT, padx=5)
        
        self.stop_button = tk.Button(control_frame, text="Остановить", 
                                    command=self.stop_fishing,
                                    bg="red", fg="white", font=("Arial", 12, "bold"),
                                    width=20, height=2, state=tk.DISABLED)
        self.stop_button.pack(side=tk.LEFT, padx=5)
        
        # Настройки (сворачиваемые)
        settings_frame = tk.LabelFrame(parent, text="Настройки (нажмите для раскрытия)", 
                                       padx=10, pady=10)
        settings_frame.pack(pady=10, padx=10, fill=tk.BOTH, expand=True)
        
        # Создаем notebook для вкладок
        notebook = ttk.Notebook(settings_frame)
        notebook.pack(fill=tk.BOTH, expand=True)
        
        # Вкладка: Цвета и позиции
        colors_tab = ttk.Frame(notebook)
        notebook.add(colors_tab, text="Цвета и позиции")
        self.create_colors_tab(colors_tab)
        
        # Вкладка: Задержки
        delays_tab = ttk.Frame(notebook)
        notebook.add(delays_tab, text="Задержки")
        self.create_delays_tab(delays_tab)
        
        # Вкладка: Аудио
        audio_tab = ttk.Frame(notebook)
        notebook.add(audio_tab, text="Аудио")
        self.create_audio_tab(audio_tab)
        
        # Вкладка: Патрулирование
        patrol_tab = ttk.Frame(notebook)
        notebook.add(patrol_tab, text="Патрулирование")
        self.create_patrol_tab(patrol_tab)
        
        # Вкладка: Тест
        test_tab = ttk.Frame(notebook)
        notebook.add(test_tab, text="Тест")
        self.create_test_tab(test_tab)
        
        # Кнопка сохранения настроек
        tk.Button(settings_frame, text="Применить настройки", 
                 command=self.apply_settings).pack(pady=5)
        
        # Информация об автосохранении
        info_label = tk.Label(settings_frame, 
                             text="💾 Настройки автоматически сохраняются при изменении",
                             font=("Arial", 8), fg="gray")
        info_label.pack(pady=2)
    
    def create_colors_tab(self, parent):
        """Создать вкладку с настройками цветов и позиций"""
        row = 0
        
        # Зеленая полоса
        tk.Label(parent, text="Цвет зеленой полосы (hex):").grid(row=row, column=0, 
                                                                  sticky=tk.W, pady=5, padx=5)
        green_color_entry = tk.Entry(parent, textvariable=self.green_color_var, width=15)
        green_color_entry.grid(row=row, column=1, pady=5)
        green_color_entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
        row += 1
        
        pos_frame_green = tk.Frame(parent)
        pos_frame_green.grid(row=row, column=0, columnspan=2, sticky=tk.W, pady=5, padx=5)
        tk.Label(pos_frame_green, text="Позиция зеленой полосы (фиксированная):").pack(side=tk.LEFT, padx=5)
        tk.Label(pos_frame_green, text=f"{GREEN_BAR_POS[0]}, {GREEN_BAR_POS[1]}", 
                font=("Arial", 9, "bold"), fg="green").pack(side=tk.LEFT, padx=5)
        tk.Button(pos_frame_green, text="Показать на экране", command=lambda: self.show_marker('green'),
                 bg="lightgreen", width=15).pack(side=tk.LEFT, padx=2)
        row += 1
        
        # Синяя полоса
        tk.Label(parent, text="Цвет синей полосы (hex):").grid(row=row, column=0, 
                                                                 sticky=tk.W, pady=5, padx=5)
        blue_color_entry = tk.Entry(parent, textvariable=self.blue_color_var, width=15)
        blue_color_entry.grid(row=row, column=1, pady=5)
        blue_color_entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
        row += 1
        
        pos_frame_blue = tk.Frame(parent)
        pos_frame_blue.grid(row=row, column=0, columnspan=2, sticky=tk.W, pady=5, padx=5)
        tk.Label(pos_frame_blue, text="Позиция синей полосы (фиксированная):").pack(side=tk.LEFT, padx=5)
        tk.Label(pos_frame_blue, text=f"{BLUE_BAR_POS[0]}, {BLUE_BAR_POS[1]}", 
                font=("Arial", 9, "bold"), fg="blue").pack(side=tk.LEFT, padx=5)
        tk.Button(pos_frame_blue, text="Показать на экране", command=lambda: self.show_marker('blue'),
                 bg="lightblue", width=15).pack(side=tk.LEFT, padx=2)
        row += 1
        
        # Позиция приманки
        pos_frame_bait = tk.Frame(parent)
        pos_frame_bait.grid(row=row, column=0, columnspan=2, sticky=tk.W, pady=5, padx=5)
        tk.Label(pos_frame_bait, text="Позиция клика приманки (фиксированная):").pack(side=tk.LEFT, padx=5)
        tk.Label(pos_frame_bait, text=f"{BAIT_CLICK_POS[0]}, {BAIT_CLICK_POS[1]}", 
                font=("Arial", 9, "bold"), fg="orange").pack(side=tk.LEFT, padx=5)
        tk.Button(pos_frame_bait, text="Показать на экране", command=lambda: self.show_marker('bait'),
                 bg="lightyellow", width=15).pack(side=tk.LEFT, padx=2)
        row += 1
        
        # Кнопка для показа всех маркеров
        tk.Button(parent, text="Показать все маркеры на экране", 
                 command=self.show_all_markers,
                 bg="lightcyan", font=("Arial", 9, "bold")).grid(row=row, column=0, columnspan=2, pady=10)
        row += 1
        
        # Разные места для заброса удочек
        cast_spots_frame = tk.LabelFrame(parent, text="Места для заброса удочек", padx=10, pady=10)
        cast_spots_frame.grid(row=row, column=0, columnspan=2, sticky=tk.W+tk.E, pady=10, padx=5)
        row += 1
        
        # Статус добавления точек заброса
        self.cast_status_var = tk.StringVar(value="Готов к добавлению точек")
        cast_status_label = tk.Label(cast_spots_frame, textvariable=self.cast_status_var,
                                    font=("Arial", 9), fg="blue")
        cast_status_label.pack(pady=5)
        
        cast_buttons_frame = tk.Frame(cast_spots_frame)
        cast_buttons_frame.pack(fill=tk.X, pady=5)
        tk.Button(cast_buttons_frame, text="➕ Добавить точку", 
                 command=self.add_cast_spot,
                 bg="lightgreen", width=18, font=("Arial", 9, "bold")).pack(side=tk.LEFT, padx=5)
        tk.Button(cast_buttons_frame, text="🗑️ Очистить все", 
                 command=self.clear_cast_spots,
                 bg="lightcoral", width=15).pack(side=tk.LEFT, padx=5)
        tk.Button(cast_buttons_frame, text="👁️ Показать все", 
                 command=self.show_all_cast_spots,
                 bg="lightcyan", width=15).pack(side=tk.LEFT, padx=5)
        
        list_header_cast = tk.Frame(cast_spots_frame)
        list_header_cast.pack(fill=tk.X, pady=2)
        tk.Label(list_header_cast, text="Точки заброса:", 
                font=("Arial", 9, "bold")).pack(side=tk.LEFT)
        self.cast_count_var = tk.StringVar(value="(0 точек)")
        tk.Label(list_header_cast, textvariable=self.cast_count_var,
                font=("Arial", 9), fg="gray").pack(side=tk.LEFT, padx=5)
        
        self.cast_spots_listbox = tk.Listbox(cast_spots_frame, height=4, font=("Courier", 9))
        self.cast_spots_listbox.pack(fill=tk.X, pady=5)
        
        # Кнопки управления выбранной точкой
        cast_item_buttons = tk.Frame(cast_spots_frame)
        cast_item_buttons.pack(fill=tk.X, pady=2)
        tk.Button(cast_item_buttons, text="✏️ Редактировать", 
                 command=self.edit_selected_cast_spot,
                 bg="lightblue", width=15).pack(side=tk.LEFT, padx=2)
        tk.Button(cast_item_buttons, text="👁️ Показать", 
                 command=self.show_selected_cast_spot,
                 bg="lightyellow", width=12).pack(side=tk.LEFT, padx=2)
        tk.Button(cast_item_buttons, text="⬆️ Вверх", 
                 command=self.move_cast_spot_up,
                 bg="lightgray", width=10).pack(side=tk.LEFT, padx=2)
        tk.Button(cast_item_buttons, text="⬇️ Вниз", 
                 command=self.move_cast_spot_down,
                 bg="lightgray", width=10).pack(side=tk.LEFT, padx=2)
        tk.Button(cast_item_buttons, text="🗑️ Удалить", 
                 command=self.remove_selected_cast_spot,
                 bg="lightcoral", width=12).pack(side=tk.LEFT, padx=2)
        
        info_cast = tk.Label(cast_spots_frame, 
                            text="💡 Инструкция: Нажмите 'Добавить точку', затем кликните ЛКМ на экране в месте,\n"
                                 "где хотите забрасывать удочку. Бот будет использовать точки по очереди.",
                            font=("Arial", 8), fg="darkgreen", justify=tk.LEFT, wraplength=500)
        info_cast.pack(pady=5)
        
        # Кнопка для скрытия всех маркеров
        tk.Button(parent, text="Скрыть все маркеры", 
                 command=self.hide_all_markers,
                 bg="lightgray").grid(row=row, column=0, columnspan=2, pady=5)
    
    def create_delays_tab(self, parent):
        """Создать вкладку с настройками задержек"""
        row = 0
        
        tk.Label(parent, text="Минимальная длительность клика (мс):").grid(row=row, 
                                                                            column=0, 
                                                                            sticky=tk.W, 
                                                                            pady=5, padx=5)
        entry = tk.Entry(parent, textvariable=self.click_duration_min_var, width=15)
        entry.grid(row=row, column=1, pady=5)
        entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
        row += 1
        
        tk.Label(parent, text="Максимальная длительность клика (мс):").grid(row=row, 
                                                                             column=0, 
                                                                             sticky=tk.W, 
                                                                             pady=5, padx=5)
        entry = tk.Entry(parent, textvariable=self.click_duration_max_var, width=15)
        entry.grid(row=row, column=1, pady=5)
        entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
        row += 1
        
        tk.Label(parent, text="Ожидание после клика (мс):").grid(row=row, column=0, 
                                                                  sticky=tk.W, pady=5, padx=5)
        entry = tk.Entry(parent, textvariable=self.wait_after_click_var, width=15)
        entry.grid(row=row, column=1, pady=5)
        entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
        row += 1
        
        tk.Label(parent, text="Интервал использования приманки:").grid(row=row, column=0, 
                                                                        sticky=tk.W, pady=5, padx=5)
        entry = tk.Entry(parent, textvariable=self.bait_interval_var, width=15)
        entry.grid(row=row, column=1, pady=5)
        entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
        row += 1
        
        tk.Label(parent, text="Мин. задержка между циклами (мс):").grid(row=row, column=0, 
                                                                        sticky=tk.W, pady=5, padx=5)
        entry = tk.Entry(parent, textvariable=self.delay_min_var, width=15)
        entry.grid(row=row, column=1, pady=5)
        entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
        row += 1
        
        tk.Label(parent, text="Макс. задержка между циклах (мс):").grid(row=row, column=0, 
                                                                         sticky=tk.W, pady=5, padx=5)
        entry = tk.Entry(parent, textvariable=self.delay_max_var, width=15)
        entry.grid(row=row, column=1, pady=5)
        entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
    
    def create_patrol_tab(self, parent):
        """Создать вкладку с настройками патрулирования"""
        row = 0
        
        # Интервал патрулирования
        tk.Label(parent, text="Патрулировать каждые N циклов:").grid(row=row, column=0, 
                                                                      sticky=tk.W, pady=5, padx=5)
        self.patrol_interval_var = tk.StringVar(value="10")
        entry = tk.Entry(parent, textvariable=self.patrol_interval_var, width=15)
        entry.grid(row=row, column=1, pady=5)
        entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
        row += 1
        
        # Задержка перед патрулированием
        tk.Label(parent, text="Мин. задержка перед патрулированием (мс):").grid(row=row, column=0, 
                                                                                sticky=tk.W, pady=5, padx=5)
        self.patrol_delay_min_var = tk.StringVar(value="3000")
        entry = tk.Entry(parent, textvariable=self.patrol_delay_min_var, width=15)
        entry.grid(row=row, column=1, pady=5)
        entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
        row += 1
        
        tk.Label(parent, text="Макс. задержка перед патрулированием (мс):").grid(row=row, column=0, 
                                                                                 sticky=tk.W, pady=5, padx=5)
        self.patrol_delay_max_var = tk.StringVar(value="6000")
        entry = tk.Entry(parent, textvariable=self.patrol_delay_max_var, width=15)
        entry.grid(row=row, column=1, pady=5)
        entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
        row += 1
        
        # Время ходьбы
        tk.Label(parent, text="Мин. время ходьбы до точки (мс):").grid(row=row, column=0, 
                                                                       sticky=tk.W, pady=5, padx=5)
        self.patrol_walk_time_min_var = tk.StringVar(value="2000")
        entry = tk.Entry(parent, textvariable=self.patrol_walk_time_min_var, width=15)
        entry.grid(row=row, column=1, pady=5)
        entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
        row += 1
        
        tk.Label(parent, text="Макс. время ходьбы до точки (мс):").grid(row=row, column=0, 
                                                                         sticky=tk.W, pady=5, padx=5)
        self.patrol_walk_time_max_var = tk.StringVar(value="4000")
        entry = tk.Entry(parent, textvariable=self.patrol_walk_time_max_var, width=15)
        entry.grid(row=row, column=1, pady=5)
        entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
        row += 1
        
        # Случайное отклонение
        tk.Label(parent, text="Случайное отклонение от точки (пиксели):").grid(row=row, column=0, 
                                                                               sticky=tk.W, pady=5, padx=5)
        self.patrol_random_offset_var = tk.StringVar(value="50")
        entry = tk.Entry(parent, textvariable=self.patrol_random_offset_var, width=15)
        entry.grid(row=row, column=1, pady=5)
        entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
        row += 1
        
        # Количество точек для перемещения
        tk.Label(parent, text="Мин. точек для перемещения за раз:").grid(row=row, column=0, 
                                                                        sticky=tk.W, pady=5, padx=5)
        self.patrol_move_min_var = tk.StringVar(value="1")
        entry = tk.Entry(parent, textvariable=self.patrol_move_min_var, width=15)
        entry.grid(row=row, column=1, pady=5)
        entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
        row += 1
        
        tk.Label(parent, text="Макс. точек для перемещения за раз:").grid(row=row, column=0, 
                                                                          sticky=tk.W, pady=5, padx=5)
        self.patrol_move_max_var = tk.StringVar(value="3")
        entry = tk.Entry(parent, textvariable=self.patrol_move_max_var, width=15)
        entry.grid(row=row, column=1, pady=5)
        entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
        row += 1
        
        # Использование ПКМ
        self.patrol_use_right_click_var = tk.BooleanVar(value=True)
        tk.Checkbutton(parent, text="Использовать ПКМ для перемещения", 
                      variable=self.patrol_use_right_click_var,
                      command=self.auto_save_if_changed).grid(row=row, column=0, columnspan=2, 
                                                             sticky=tk.W, pady=5, padx=5)
        row += 1
        
        # Информация
        info_text = """
Настройки патрулирования:
- Бот будет периодически прерывать рыбалку и ходить между точками
- Это имитирует поведение реального игрока
- Минимум 2 точки для работы патрулирования
- Настройте точки в основном окне (секция "Авто-передвижение")
- Бот запоминает позицию персонажа при создании точки
- Может перемещаться по 1-3 точкам за раз (настраивается)
        """
        tk.Label(parent, text=info_text, justify=tk.LEFT, 
                font=("Arial", 9)).grid(row=row, column=0, columnspan=2, 
                                       sticky=tk.W, pady=10, padx=5)
    
    def create_audio_tab(self, parent):
        """Создать вкладку с настройками аудио"""
        row = 0
        
        tk.Label(parent, text="Порог аудио (0.011 по умолчанию):").grid(row=row, column=0, 
                                                                         sticky=tk.W, pady=5, padx=5)
        entry = tk.Entry(parent, textvariable=self.audio_threshold_var, width=15)
        entry.grid(row=row, column=1, pady=5)
        entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
        row += 1
        
        tk.Label(parent, text="Мин. итераций ожидания поклевки:").grid(row=row, column=0, 
                                                                       sticky=tk.W, pady=5, padx=5)
        self.audio_wait_min_var = tk.StringVar(value="100000")
        entry = tk.Entry(parent, textvariable=self.audio_wait_min_var, width=15)
        entry.grid(row=row, column=1, pady=5)
        entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
        row += 1
        
        tk.Label(parent, text="Макс. итераций ожидания поклевки:").grid(row=row, column=0, 
                                                                         sticky=tk.W, pady=5, padx=5)
        if not hasattr(self, 'audio_wait_max_var'):
            self.audio_wait_max_var = tk.StringVar(value="300000")
        entry = tk.Entry(parent, textvariable=self.audio_wait_max_var, width=15)
        entry.grid(row=row, column=1, pady=5)
        entry.bind('<FocusOut>', lambda e: self.auto_save_if_changed())
        row += 1
        
        info_text = """
Настройки аудио:
- Убедитесь, что громкость Albion Online установлена на максимум
- Удалите другие источники звука
- В игре: Music и Ambience выключены
- Master Volume: 17%
- Sound Effects: 30%

Порог аудио: значение звука при котором считается поклевка (0.011 = оригинал)
Максимум итераций: сколько раз проверять звук перед таймаутом (300000 = оригинал)
        """
        tk.Label(parent, text=info_text, justify=tk.LEFT, 
                font=("Arial", 9)).grid(row=row, column=0, columnspan=2, 
                                       sticky=tk.W, pady=10, padx=5)
    
    def create_test_tab(self, parent):
        """Создать вкладку для тестирования"""
        row = 0
        
        # Тест аудио
        tk.Label(parent, text="Тест аудио детекции:", font=("Arial", 10, "bold")).grid(
            row=row, column=0, columnspan=2, sticky=tk.W, pady=10, padx=5)
        row += 1
        
        self.audio_test_var = tk.StringVar(value="Нажмите кнопку для теста")
        tk.Label(parent, textvariable=self.audio_test_var, font=("Arial", 9)).grid(
            row=row, column=0, columnspan=2, sticky=tk.W, pady=5, padx=5)
        row += 1
        
        def test_audio():
            if not PYCAW_AVAILABLE:
                self.audio_test_var.set("ОШИБКА: pycaw не установлен!")
                return
            
            peak = self.bot.audio_meter.get_peak_value()
            threshold = float(self.audio_threshold_var.get())
            status = "ОК" if peak > threshold else "Низкий уровень"
            self.audio_test_var.set(f"Пиковое значение: {peak:.6f} | Порог: {threshold} | {status}")
        
        tk.Button(parent, text="Тест аудио", command=test_audio, width=20).grid(
            row=row, column=0, columnspan=2, pady=5)
        row += 1
        
        # Тест цветов
        tk.Label(parent, text="\nТест детекции цветов:", font=("Arial", 10, "bold")).grid(
            row=row, column=0, columnspan=2, sticky=tk.W, pady=10, padx=5)
        row += 1
        
        self.color_test_var = tk.StringVar(value="Нажмите кнопку для теста")
        tk.Label(parent, textvariable=self.color_test_var, font=("Arial", 9)).grid(
            row=row, column=0, columnspan=2, sticky=tk.W, pady=5, padx=5)
        row += 1
        
        def test_colors():
            try:
                # Тест зеленой полосы
                green_pos = self.green_pos_var.get().split(',')
                green_x, green_y = int(green_pos[0]), int(green_pos[1])
                green_color = int(self.green_color_var.get(), 16)
                green_found = self.bot.pixel_search(green_x, green_y, green_x, green_y, green_color, 50)
                
                # Тест синей полосы
                blue_pos = self.blue_pos_var.get().split(',')
                blue_x, blue_y = int(blue_pos[0]), int(blue_pos[1])
                blue_color = int(self.blue_color_var.get(), 16)
                blue_found = self.bot.pixel_search(blue_x, blue_y, blue_x, blue_y, blue_color, 30)
                
                green_pixel = self.bot.get_pixel_color(green_x, green_y)
                blue_pixel = self.bot.get_pixel_color(blue_x, blue_y)
                
                result = (f"Зеленая: {'НАЙДЕНА' if green_found else 'НЕ найдена'} "
                         f"(пиксель: 0x{green_pixel:06X}, ожидается: 0x{green_color:06X})\n"
                         f"Синяя: {'НАЙДЕНА' if blue_found else 'НЕ найдена'} "
                         f"(пиксель: 0x{blue_pixel:06X}, ожидается: 0x{blue_color:06X})")
                self.color_test_var.set(result)
            except Exception as e:
                self.color_test_var.set(f"Ошибка: {e}")
        
        tk.Button(parent, text="Тест цветов", command=test_colors, width=20).grid(
            row=row, column=0, columnspan=2, pady=5)
    
    def show_marker(self, marker_type):
        """Показать маркер на экране для указанного типа координаты"""
        try:
            if marker_type == 'green':
                pos_str = self.green_pos_var.get()
                color = 'green'
                label = 'Зеленая полоса'
            elif marker_type == 'blue':
                pos_str = self.blue_pos_var.get()
                color = 'blue'
                label = 'Синяя полоса'
            elif marker_type == 'bait':
                pos_str = self.bait_pos_var.get()
                color = 'yellow'
                label = 'Приманка'
            else:
                return
            
            x, y = map(int, pos_str.split(','))
            self._create_marker_window(x, y, color, label)
        except Exception as e:
            messagebox.showerror("Ошибка", f"Не удалось показать маркер: {e}")
    
    def show_all_markers(self):
        """Показать все маркеры на экране"""
        self.hide_all_markers()  # Сначала скрываем старые
        
        try:
            # Зеленая полоса
            green_pos = self.green_pos_var.get().split(',')
            x, y = int(green_pos[0]), int(green_pos[1])
            self._create_marker_window(x, y, 'green', 'Зеленая полоса')
            
            # Синяя полоса
            blue_pos = self.blue_pos_var.get().split(',')
            x, y = int(blue_pos[0]), int(blue_pos[1])
            self._create_marker_window(x, y, 'blue', 'Синяя полоса')
            
            # Приманка
            bait_pos = self.bait_pos_var.get().split(',')
            x, y = int(bait_pos[0]), int(bait_pos[1])
            self._create_marker_window(x, y, 'yellow', 'Приманка')
        except Exception as e:
            messagebox.showerror("Ошибка", f"Не удалось показать маркеры: {e}")
    
    def hide_all_markers(self):
        """Скрыть все маркеры"""
        for window in self.marker_windows:
            try:
                window.destroy()
            except:
                pass
        self.marker_windows.clear()
    
    def _create_marker_window(self, x, y, color, label):
        """Создать окно-маркер на экране"""
        try:
            # Создаем прозрачное окно
            marker = tk.Toplevel(self.root)
            marker.overrideredirect(True)  # Убираем рамку
            marker.attributes('-topmost', True)  # Поверх всех окон
            
            # Устанавливаем размер и позицию
            size = 40
            marker.geometry(f"{size*2}x{size*2 + 20}+{x-size}+{y-size-10}")
            
            # Делаем окно прозрачным (где нет содержимого)
            try:
                marker.attributes('-alpha', 0.9)  # Почти непрозрачное для лучшей видимости
            except:
                pass
            
            # Создаем canvas для рисования
            canvas = tk.Canvas(marker, width=size*2, height=size*2 + 20, 
                             highlightthickness=0, bg='black')
            canvas.pack()
            
            # Рисуем крест (более толстый и заметный)
            center = size
            line_width = 4
            canvas.create_line(center - size//2, center, center + size//2, center, 
                             fill=color, width=line_width)
            canvas.create_line(center, center - size//2, center, center + size//2, 
                             fill=color, width=line_width)
            
            # Рисуем круг (более толстый)
            canvas.create_oval(center - size//2, center - size//2, 
                             center + size//2, center + size//2,
                             outline=color, width=3)
            
            # Добавляем текст с фоном для читаемости
            text_y = size*2 + 5
            canvas.create_rectangle(5, text_y - 8, size*2 - 5, text_y + 8, 
                                  fill='black', outline=color, width=1)
            canvas.create_text(center, text_y, text=label[:12], 
                             fill=color, font=("Arial", 9, "bold"))
            
            # Добавляем координаты
            coord_text = f"({x}, {y})"
            canvas.create_rectangle(5, text_y + 10, size*2 - 5, text_y + 25, 
                                  fill='black', outline=color, width=1)
            canvas.create_text(center, text_y + 17, text=coord_text, 
                             fill=color, font=("Arial", 7))
            
            self.marker_windows.append(marker)
            
            # Автоматически скрываем через 15 секунд (увеличено для удобства)
            marker.after(15000, lambda: self._hide_marker(marker))
        except Exception as e:
            print(f"Ошибка создания маркера: {e}")
            import traceback
            traceback.print_exc()
    
    def _hide_marker(self, marker):
        """Скрыть конкретный маркер"""
        try:
            if marker in self.marker_windows:
                self.marker_windows.remove(marker)
            marker.destroy()
        except:
            pass
    
    def select_mode(self, mode):
        """Выбрать режим и начать выбор точек"""
        self.current_mode = mode
        self.bot.set_mode(mode)
        self.current_spot_index = 0
        
        # Автоматически сохраняем режим
        self.save_settings()
        
        messagebox.showinfo("Выбор точек", 
                          f"Выбран режим: {mode} точка(и)\n"
                          f"Кликните на точку {self.current_spot_index + 1}")
        
        self.selecting_spot = True
        self.setup_spot_selection()
    
    def setup_spot_selection(self):
        """Настроить выбор точек кликом мыши"""
        def on_click(x, y, button, pressed):
            if pressed and button == mouse.Button.left and self.selecting_spot:
                self.bot.set_spot(self.current_spot_index, x, y)
                self.spots_labels[self.current_spot_index].config(
                    text=f"Точка {self.current_spot_index + 1}: ({x}, {y})"
                )
                
                # Отправляем 's' для остановки персонажа
                pyautogui.press('s')
                time.sleep(0.2)
                
                # Автоматически сохраняем настройки
                self.save_settings()
                
                self.current_spot_index += 1
                
                if self.current_spot_index >= self.current_mode:
                    self.selecting_spot = False
                    self.root.after(0, lambda: messagebox.showinfo("Готово", "Все точки выбраны! Нажмите 'Начать рыбалку'"))
                else:
                    self.root.after(0, lambda: messagebox.showinfo("Следующая точка", 
                                      f"Кликните на точку {self.current_spot_index + 1}"))
        
        # Обновляем обработчик кликов
        if hasattr(self, 'mouse_listener'):
            self.mouse_listener.stop()
        
        self.mouse_listener = mouse.Listener(on_click=on_click)
        self.mouse_listener.start()
    
    def setup_mouse_listener(self):
        """Настроить слушатель мыши"""
        def on_click(x, y, button, pressed):
            if pressed and button == mouse.Button.left and self.selecting_spot:
                self.bot.set_spot(self.current_spot_index, x, y)
                self.spots_labels[self.current_spot_index].config(
                    text=f"Точка {self.current_spot_index + 1}: ({x}, {y})"
                )
                
                pyautogui.press('s')
                time.sleep(0.2)
                
                self.current_spot_index += 1
                
                if self.current_spot_index >= self.current_mode:
                    self.selecting_spot = False
                    self.root.after(0, lambda: messagebox.showinfo("Готово", "Все точки выбраны! Нажмите 'Начать рыбалку'"))
                else:
                    self.root.after(0, lambda: messagebox.showinfo("Следующая точка", 
                                      f"Кликните на точку {self.current_spot_index + 1}"))
        
        self.mouse_listener = mouse.Listener(on_click=on_click)
        self.mouse_listener.start()
    
    def toggle_patrol(self):
        """Включить/выключить патрулирование"""
        self.bot.patrol_enabled = self.patrol_enabled_var.get()
        self.save_settings()
        print(f"Патрулирование: {'включено' if self.bot.patrol_enabled else 'выключено'}")
    
    def add_patrol_point(self):
        """Добавить точку патрулирования"""
        if not hasattr(self, 'selecting_patrol_point'):
            self.selecting_patrol_point = False
        
        if self.selecting_patrol_point:
            self.patrol_status_var.set("⚠️ Уже идет выбор точки. Кликните ЛКМ на экране.")
            return
        
        self.selecting_patrol_point = True
        self.patrol_status_var.set("🖱️ Кликните ЛКМ на экране для добавления точки патрулирования...")
        
        def on_click(x, y, button, pressed):
            if pressed and button == mouse.Button.left and self.selecting_patrol_point:
                try:
                    # Запоминаем позицию где стоит персонаж (используем ПКМ для перемещения)
                    # Сначала перемещаем персонажа на эту точку ПКМ
                    if self.bot.patrol_use_right_click:
                        self.patrol_status_var.set("🚶 Перемещаю персонажа на точку...")
                        pyautogui.rightClick(x, y)
                        time.sleep(1.0)  # Ждем пока персонаж дойдет до точки
                        pyautogui.press('s')  # Останавливаем персонажа
                        time.sleep(0.3)
                    
                    # Запоминаем координаты куда кликнули (это и есть точка патрулирования)
                    self.bot.patrol_points.append((x, y))
                    self.update_patrol_listbox()
                    self.selecting_patrol_point = False
                    self.save_settings()
                    
                    # Показываем маркер на добавленной точке
                    self._create_marker_window(x, y, 'cyan', f'Патруль {len(self.bot.patrol_points)}')
                    
                    self.patrol_status_var.set(f"✅ Точка {len(self.bot.patrol_points)} добавлена: ({x}, {y})")
                    self.root.after(0, lambda: messagebox.showinfo("Готово", 
                        f"Точка патрулирования #{len(self.bot.patrol_points)} добавлена!\n"
                        f"Координаты: ({x}, {y})\n\n"
                        f"Всего точек: {len(self.bot.patrol_points)}"))
                    return False
                except Exception as e:
                    self.selecting_patrol_point = False
                    self.patrol_status_var.set(f"❌ Ошибка: {e}")
                    return False
        
        if hasattr(self, 'patrol_listener'):
            try:
                self.patrol_listener.stop()
            except:
                pass
        
        self.patrol_listener = mouse.Listener(on_click=on_click)
        self.patrol_listener.start()
    
    def remove_selected_patrol_point(self):
        """Удалить выбранную точку патрулирования"""
        selection = self.patrol_listbox.curselection()
        if not selection:
            messagebox.showwarning("Предупреждение", "Выберите точку для удаления")
            return
        
        index = selection[0]
        if 0 <= index < len(self.bot.patrol_points):
            removed = self.bot.patrol_points.pop(index)
            self.update_patrol_listbox()
            self.save_settings()
            self.patrol_status_var.set(f"🗑️ Точка {index+1} удалена")
            messagebox.showinfo("Готово", f"Точка #{index+1} удалена: ({removed[0]}, {removed[1]})")
    
    def edit_selected_patrol_point(self):
        """Редактировать выбранную точку патрулирования"""
        selection = self.patrol_listbox.curselection()
        if not selection:
            messagebox.showwarning("Предупреждение", "Выберите точку для редактирования")
            return
        
        index = selection[0]
        if 0 <= index < len(self.bot.patrol_points):
            current_point = self.bot.patrol_points[index]
            
            # Создаем окно для редактирования
            edit_window = tk.Toplevel(self.root)
            edit_window.title(f"Редактирование точки #{index+1}")
            edit_window.geometry("300x150")
            edit_window.transient(self.root)
            edit_window.grab_set()
            
            tk.Label(edit_window, text=f"Точка #{index+1}", font=("Arial", 10, "bold")).pack(pady=5)
            
            coord_frame = tk.Frame(edit_window)
            coord_frame.pack(pady=10)
            
            tk.Label(coord_frame, text="X:").grid(row=0, column=0, padx=5)
            x_var = tk.StringVar(value=str(current_point[0]))
            x_entry = tk.Entry(coord_frame, textvariable=x_var, width=10)
            x_entry.grid(row=0, column=1, padx=5)
            
            tk.Label(coord_frame, text="Y:").grid(row=0, column=2, padx=5)
            y_var = tk.StringVar(value=str(current_point[1]))
            y_entry = tk.Entry(coord_frame, textvariable=y_var, width=10)
            y_entry.grid(row=0, column=3, padx=5)
            
            def save_edit():
                try:
                    new_x = int(x_var.get())
                    new_y = int(y_var.get())
                    self.bot.patrol_points[index] = (new_x, new_y)
                    self.update_patrol_listbox()
                    self.save_settings()
                    self.patrol_status_var.set(f"✏️ Точка {index+1} обновлена: ({new_x}, {new_y})")
                    edit_window.destroy()
                    messagebox.showinfo("Готово", f"Точка #{index+1} обновлена!")
                except ValueError:
                    messagebox.showerror("Ошибка", "Введите корректные числа")
            
            tk.Button(edit_window, text="Сохранить", command=save_edit,
                     bg="lightgreen", width=15).pack(pady=10)
    
    def show_selected_patrol_point(self):
        """Показать выбранную точку патрулирования на экране"""
        selection = self.patrol_listbox.curselection()
        if not selection:
            messagebox.showwarning("Предупреждение", "Выберите точку для показа")
            return
        
        index = selection[0]
        if 0 <= index < len(self.bot.patrol_points):
            point = self.bot.patrol_points[index]
            self._create_marker_window(point[0], point[1], 'cyan', f'Патруль {index+1}')
            self.patrol_status_var.set(f"👁️ Показана точка {index+1}: ({point[0]}, {point[1]})")
    
    def show_all_patrol_points(self):
        """Показать все точки патрулирования на экране"""
        if len(self.bot.patrol_points) == 0:
            messagebox.showinfo("Информация", "Нет точек для отображения")
            return
        
        self.hide_all_markers()
        for i, point in enumerate(self.bot.patrol_points):
            self._create_marker_window(point[0], point[1], 'cyan', f'Патруль {i+1}')
        self.patrol_status_var.set(f"👁️ Показано {len(self.bot.patrol_points)} точек")
    
    def move_patrol_point_up(self):
        """Переместить выбранную точку патрулирования вверх"""
        selection = self.patrol_listbox.curselection()
        if not selection:
            messagebox.showwarning("Предупреждение", "Выберите точку для перемещения")
            return
        
        index = selection[0]
        if index > 0:
            self.bot.patrol_points[index], self.bot.patrol_points[index-1] = \
                self.bot.patrol_points[index-1], self.bot.patrol_points[index]
            self.update_patrol_listbox()
            self.patrol_listbox.selection_set(index-1)
            self.save_settings()
            self.patrol_status_var.set(f"⬆️ Точка {index+1} перемещена вверх")
    
    def move_patrol_point_down(self):
        """Переместить выбранную точку патрулирования вниз"""
        selection = self.patrol_listbox.curselection()
        if not selection:
            messagebox.showwarning("Предупреждение", "Выберите точку для перемещения")
            return
        
        index = selection[0]
        if index < len(self.bot.patrol_points) - 1:
            self.bot.patrol_points[index], self.bot.patrol_points[index+1] = \
                self.bot.patrol_points[index+1], self.bot.patrol_points[index]
            self.update_patrol_listbox()
            self.patrol_listbox.selection_set(index+1)
            self.save_settings()
            self.patrol_status_var.set(f"⬇️ Точка {index+1} перемещена вниз")
    
    def clear_patrol_points(self):
        """Очистить все точки патрулирования"""
        if len(self.bot.patrol_points) == 0:
            return
        
        if messagebox.askyesno("Подтверждение", f"Удалить все {len(self.bot.patrol_points)} точек патрулирования?"):
            self.bot.patrol_points.clear()
            self.update_patrol_listbox()
            self.save_settings()
            self.patrol_status_var.set("🗑️ Все точки удалены")
            self.hide_all_markers()
    
    def update_patrol_listbox(self):
        """Обновить список точек патрулирования"""
        self.patrol_listbox.delete(0, tk.END)
        for i, point in enumerate(self.bot.patrol_points):
            self.patrol_listbox.insert(tk.END, f"{i+1:2d}. X:{point[0]:4d} Y:{point[1]:4d}")
        
        # Обновляем счетчик
        count = len(self.bot.patrol_points)
        if hasattr(self, 'patrol_count_var'):
            self.patrol_count_var.set(f"({count} {'точка' if count == 1 else 'точек' if count < 5 else 'точек'})")
    
    def add_cast_spot(self):
        """Добавить точку для заброса удочки"""
        if not hasattr(self, 'selecting_cast_spot'):
            self.selecting_cast_spot = False
        
        if self.selecting_cast_spot:
            self.cast_status_var.set("⚠️ Уже идет выбор точки. Кликните ЛКМ на экране.")
            return
        
        self.selecting_cast_spot = True
        self.cast_status_var.set("🖱️ Кликните ЛКМ на экране в месте для заброса удочки...")
        
        def on_click(x, y, button, pressed):
            if pressed and button == mouse.Button.left and self.selecting_cast_spot:
                try:
                    self.bot.cast_spots.append((x, y))
                    self.update_cast_spots_listbox()
                    self.selecting_cast_spot = False
                    self.save_settings()
                    
                    # Показываем маркер на добавленной точке
                    self._create_marker_window(x, y, 'yellow', f'Заброс {len(self.bot.cast_spots)}')
                    
                    self.cast_status_var.set(f"✅ Точка {len(self.bot.cast_spots)} добавлена: ({x}, {y})")
                    self.root.after(0, lambda: messagebox.showinfo("Готово", 
                        f"Точка заброса #{len(self.bot.cast_spots)} добавлена!\n"
                        f"Координаты: ({x}, {y})\n\n"
                        f"Всего точек: {len(self.bot.cast_spots)}"))
                    return False
                except Exception as e:
                    self.selecting_cast_spot = False
                    self.cast_status_var.set(f"❌ Ошибка: {e}")
                    return False
        
        if hasattr(self, 'cast_listener'):
            try:
                self.cast_listener.stop()
            except:
                pass
        
        self.cast_listener = mouse.Listener(on_click=on_click)
        self.cast_listener.start()
    
    def remove_selected_cast_spot(self):
        """Удалить выбранную точку заброса"""
        selection = self.cast_spots_listbox.curselection()
        if not selection:
            messagebox.showwarning("Предупреждение", "Выберите точку для удаления")
            return
        
        index = selection[0]
        if 0 <= index < len(self.bot.cast_spots):
            removed = self.bot.cast_spots.pop(index)
            self.update_cast_spots_listbox()
            self.save_settings()
            self.cast_status_var.set(f"🗑️ Точка {index+1} удалена")
            messagebox.showinfo("Готово", f"Точка #{index+1} удалена: ({removed[0]}, {removed[1]})")
    
    def edit_selected_cast_spot(self):
        """Редактировать выбранную точку заброса"""
        selection = self.cast_spots_listbox.curselection()
        if not selection:
            messagebox.showwarning("Предупреждение", "Выберите точку для редактирования")
            return
        
        index = selection[0]
        if 0 <= index < len(self.bot.cast_spots):
            current_point = self.bot.cast_spots[index]
            
            # Создаем окно для редактирования
            edit_window = tk.Toplevel(self.root)
            edit_window.title(f"Редактирование точки заброса #{index+1}")
            edit_window.geometry("300x150")
            edit_window.transient(self.root)
            edit_window.grab_set()
            
            tk.Label(edit_window, text=f"Точка заброса #{index+1}", font=("Arial", 10, "bold")).pack(pady=5)
            
            coord_frame = tk.Frame(edit_window)
            coord_frame.pack(pady=10)
            
            tk.Label(coord_frame, text="X:").grid(row=0, column=0, padx=5)
            x_var = tk.StringVar(value=str(current_point[0]))
            x_entry = tk.Entry(coord_frame, textvariable=x_var, width=10)
            x_entry.grid(row=0, column=1, padx=5)
            
            tk.Label(coord_frame, text="Y:").grid(row=0, column=2, padx=5)
            y_var = tk.StringVar(value=str(current_point[1]))
            y_entry = tk.Entry(coord_frame, textvariable=y_var, width=10)
            y_entry.grid(row=0, column=3, padx=5)
            
            def save_edit():
                try:
                    new_x = int(x_var.get())
                    new_y = int(y_var.get())
                    self.bot.cast_spots[index] = (new_x, new_y)
                    self.update_cast_spots_listbox()
                    self.save_settings()
                    self.cast_status_var.set(f"✏️ Точка {index+1} обновлена: ({new_x}, {new_y})")
                    edit_window.destroy()
                    messagebox.showinfo("Готово", f"Точка #{index+1} обновлена!")
                except ValueError:
                    messagebox.showerror("Ошибка", "Введите корректные числа")
            
            tk.Button(edit_window, text="Сохранить", command=save_edit,
                     bg="lightgreen", width=15).pack(pady=10)
    
    def show_selected_cast_spot(self):
        """Показать выбранную точку заброса на экране"""
        selection = self.cast_spots_listbox.curselection()
        if not selection:
            messagebox.showwarning("Предупреждение", "Выберите точку для показа")
            return
        
        index = selection[0]
        if 0 <= index < len(self.bot.cast_spots):
            point = self.bot.cast_spots[index]
            self._create_marker_window(point[0], point[1], 'yellow', f'Заброс {index+1}')
            self.cast_status_var.set(f"👁️ Показана точка {index+1}: ({point[0]}, {point[1]})")
    
    def show_all_cast_spots(self):
        """Показать все точки заброса на экране"""
        if len(self.bot.cast_spots) == 0:
            messagebox.showinfo("Информация", "Нет точек для отображения")
            return
        
        self.hide_all_markers()
        for i, point in enumerate(self.bot.cast_spots):
            self._create_marker_window(point[0], point[1], 'yellow', f'Заброс {i+1}')
        self.cast_status_var.set(f"👁️ Показано {len(self.bot.cast_spots)} точек")
    
    def move_cast_spot_up(self):
        """Переместить выбранную точку заброса вверх"""
        selection = self.cast_spots_listbox.curselection()
        if not selection:
            messagebox.showwarning("Предупреждение", "Выберите точку для перемещения")
            return
        
        index = selection[0]
        if index > 0:
            self.bot.cast_spots[index], self.bot.cast_spots[index-1] = \
                self.bot.cast_spots[index-1], self.bot.cast_spots[index]
            self.update_cast_spots_listbox()
            self.cast_spots_listbox.selection_set(index-1)
            self.save_settings()
            self.cast_status_var.set(f"⬆️ Точка {index+1} перемещена вверх")
    
    def move_cast_spot_down(self):
        """Переместить выбранную точку заброса вниз"""
        selection = self.cast_spots_listbox.curselection()
        if not selection:
            messagebox.showwarning("Предупреждение", "Выберите точку для перемещения")
            return
        
        index = selection[0]
        if index < len(self.bot.cast_spots) - 1:
            self.bot.cast_spots[index], self.bot.cast_spots[index+1] = \
                self.bot.cast_spots[index+1], self.bot.cast_spots[index]
            self.update_cast_spots_listbox()
            self.cast_spots_listbox.selection_set(index+1)
            self.save_settings()
            self.cast_status_var.set(f"⬇️ Точка {index+1} перемещена вниз")
    
    def clear_cast_spots(self):
        """Очистить все точки заброса"""
        if len(self.bot.cast_spots) == 0:
            return
        
        if messagebox.askyesno("Подтверждение", f"Удалить все {len(self.bot.cast_spots)} точек заброса?"):
            self.bot.cast_spots.clear()
            self.update_cast_spots_listbox()
            self.save_settings()
            self.cast_status_var.set("🗑️ Все точки удалены")
            self.hide_all_markers()
    
    def update_cast_spots_listbox(self):
        """Обновить список точек заброса"""
        self.cast_spots_listbox.delete(0, tk.END)
        for i, point in enumerate(self.bot.cast_spots):
            self.cast_spots_listbox.insert(tk.END, f"{i+1:2d}. X:{point[0]:4d} Y:{point[1]:4d}")
        
        # Обновляем счетчик
        count = len(self.bot.cast_spots)
        if hasattr(self, 'cast_count_var'):
            self.cast_count_var.set(f"({count} {'точка' if count == 1 else 'точек' if count < 5 else 'точек'})")
    
    def save_settings(self):
        """Сохранить настройки в файл"""
        try:
            settings = {
                'green_color': self.green_color_var.get(),
                'blue_color': self.blue_color_var.get(),
                'green_pos': self.green_pos_var.get(),
                'blue_pos': self.blue_pos_var.get(),
                'bait_pos': self.bait_pos_var.get(),
                'click_duration_min': self.click_duration_min_var.get(),
                'click_duration_max': self.click_duration_max_var.get(),
                'wait_after_click': self.wait_after_click_var.get(),
                'bait_interval': self.bait_interval_var.get(),
                'delay_min': self.delay_min_var.get(),
                'delay_max': self.delay_max_var.get(),
                'audio_threshold': self.audio_threshold_var.get(),
                'audio_wait_max': self.audio_wait_max_var.get() if hasattr(self, 'audio_wait_max_var') else "300000",
                'spots': [
                    list(self.bot.spots[0]) if self.bot.spots[0] != (0, 0) else None,
                    list(self.bot.spots[1]) if self.bot.spots[1] != (0, 0) else None,
                    list(self.bot.spots[2]) if self.bot.spots[2] != (0, 0) else None,
                ],
                'mode': self.bot.mode,
                'patrol_enabled': self.bot.patrol_enabled,
                'patrol_points': [list(p) for p in self.bot.patrol_points],
                'patrol_interval': self.patrol_interval_var.get() if hasattr(self, 'patrol_interval_var') else "10",
                'patrol_delay_min': self.patrol_delay_min_var.get() if hasattr(self, 'patrol_delay_min_var') else "3000",
                'patrol_delay_max': self.patrol_delay_max_var.get() if hasattr(self, 'patrol_delay_max_var') else "6000",
                'patrol_walk_time_min': self.patrol_walk_time_min_var.get() if hasattr(self, 'patrol_walk_time_min_var') else "2000",
                'patrol_walk_time_max': self.patrol_walk_time_max_var.get() if hasattr(self, 'patrol_walk_time_max_var') else "4000",
                'patrol_random_offset': self.patrol_random_offset_var.get() if hasattr(self, 'patrol_random_offset_var') else "50",
                'patrol_move_min': self.patrol_move_min_var.get() if hasattr(self, 'patrol_move_min_var') else "1",
                'patrol_move_max': self.patrol_move_max_var.get() if hasattr(self, 'patrol_move_max_var') else "3",
                'patrol_use_right_click': self.patrol_use_right_click_var.get() if hasattr(self, 'patrol_use_right_click_var') else True,
                'cast_spots': [list(p) for p in self.bot.cast_spots],
                'audio_wait_min': self.audio_wait_min_var.get() if hasattr(self, 'audio_wait_min_var') else "100000",
                'cast_power_min': self.cast_power_min_var.get() if hasattr(self, 'cast_power_min_var') else "850",
                'cast_power_max': self.cast_power_max_var.get() if hasattr(self, 'cast_power_max_var') else "1050"
            }
            
            with open(SETTINGS_FILE, 'w', encoding='utf-8') as f:
                json.dump(settings, f, indent=2, ensure_ascii=False)
            
            print(f"[GUI] Настройки сохранены в {SETTINGS_FILE}")
            return True
        except Exception as e:
            print(f"[GUI] Ошибка сохранения настроек: {e}")
            return False
    
    def load_settings(self):
        """Загрузить настройки из файла"""
        try:
            if not os.path.exists(SETTINGS_FILE):
                print(f"[GUI] Файл настроек {SETTINGS_FILE} не найден, используем значения по умолчанию")
                return False
            
            with open(SETTINGS_FILE, 'r', encoding='utf-8') as f:
                settings = json.load(f)
            
            # Загружаем настройки цветов и позиций
            if 'green_color' in settings:
                self.green_color_var.set(settings['green_color'])
            if 'blue_color' in settings:
                self.blue_color_var.set(settings['blue_color'])
            if 'green_pos' in settings:
                self.green_pos_var.set(settings['green_pos'])
            if 'blue_pos' in settings:
                self.blue_pos_var.set(settings['blue_pos'])
            if 'bait_pos' in settings:
                self.bait_pos_var.set(settings['bait_pos'])
            
            # Загружаем настройки задержек
            if 'click_duration_min' in settings:
                self.click_duration_min_var.set(settings['click_duration_min'])
            if 'click_duration_max' in settings:
                self.click_duration_max_var.set(settings['click_duration_max'])
            if 'wait_after_click' in settings:
                self.wait_after_click_var.set(settings['wait_after_click'])
            if 'bait_interval' in settings:
                self.bait_interval_var.set(settings['bait_interval'])
            if 'delay_min' in settings:
                self.delay_min_var.set(settings['delay_min'])
            if 'delay_max' in settings:
                self.delay_max_var.set(settings['delay_max'])
            if 'audio_threshold' in settings:
                self.audio_threshold_var.set(settings['audio_threshold'])
            if 'audio_wait_max' in settings and hasattr(self, 'audio_wait_max_var'):
                self.audio_wait_max_var.set(settings['audio_wait_max'])
            
            # Загружаем точки рыбалки
            if 'spots' in settings and settings['spots']:
                for i, spot in enumerate(settings['spots']):
                    if spot and len(spot) == 2:
                        self.bot.set_spot(i, spot[0], spot[1])
                        # Обновляем отображение в GUI
                        if hasattr(self, 'spots_labels') and i < len(self.spots_labels):
                            self.spots_labels[i].config(
                                text=f"Точка {i+1}: ({spot[0]}, {spot[1]})"
                            )
            
            # Загружаем режим
            if 'mode' in settings:
                self.bot.set_mode(settings['mode'])
                self.current_mode = settings['mode']
            
            # Загружаем настройки патрулирования
            if 'patrol_enabled' in settings:
                self.bot.patrol_enabled = settings['patrol_enabled']
                if hasattr(self, 'patrol_enabled_var'):
                    self.patrol_enabled_var.set(settings['patrol_enabled'])
            
            if 'patrol_points' in settings:
                self.bot.patrol_points = [tuple(p) for p in settings['patrol_points']]
                if hasattr(self, 'patrol_listbox'):
                    self.update_patrol_listbox()
            
            if 'patrol_interval' in settings and hasattr(self, 'patrol_interval_var'):
                self.patrol_interval_var.set(settings['patrol_interval'])
            if 'patrol_delay_min' in settings and hasattr(self, 'patrol_delay_min_var'):
                self.patrol_delay_min_var.set(settings['patrol_delay_min'])
            if 'patrol_delay_max' in settings and hasattr(self, 'patrol_delay_max_var'):
                self.patrol_delay_max_var.set(settings['patrol_delay_max'])
            if 'patrol_walk_time_min' in settings and hasattr(self, 'patrol_walk_time_min_var'):
                self.patrol_walk_time_min_var.set(settings['patrol_walk_time_min'])
            if 'patrol_walk_time_max' in settings and hasattr(self, 'patrol_walk_time_max_var'):
                self.patrol_walk_time_max_var.set(settings['patrol_walk_time_max'])
            if 'patrol_random_offset' in settings and hasattr(self, 'patrol_random_offset_var'):
                self.patrol_random_offset_var.set(settings['patrol_random_offset'])
            if 'patrol_move_min' in settings and hasattr(self, 'patrol_move_min_var'):
                self.patrol_move_min_var.set(settings['patrol_move_min'])
            if 'patrol_move_max' in settings and hasattr(self, 'patrol_move_max_var'):
                self.patrol_move_max_var.set(settings['patrol_move_max'])
            if 'patrol_use_right_click' in settings and hasattr(self, 'patrol_use_right_click_var'):
                self.patrol_use_right_click_var.set(settings['patrol_use_right_click'])
            
            # Загружаем точки заброса
            if 'cast_spots' in settings:
                self.bot.cast_spots = [tuple(p) for p in settings['cast_spots']]
                if hasattr(self, 'cast_spots_listbox'):
                    self.update_cast_spots_listbox()
            
            if 'audio_wait_min' in settings and hasattr(self, 'audio_wait_min_var'):
                self.audio_wait_min_var.set(settings['audio_wait_min'])
            if 'cast_power_min' in settings and hasattr(self, 'cast_power_min_var'):
                self.cast_power_min_var.set(settings['cast_power_min'])
            if 'cast_power_max' in settings and hasattr(self, 'cast_power_max_var'):
                self.cast_power_max_var.set(settings['cast_power_max'])
            
            print(f"[GUI] Настройки загружены из {SETTINGS_FILE}")
            return True
        except Exception as e:
            print(f"[GUI] Ошибка загрузки настроек: {e}")
            import traceback
            traceback.print_exc()
            return False
    
    def auto_save_if_changed(self):
        """Автоматически сохранить настройки если они изменились"""
        try:
            # Небольшая задержка чтобы избежать частых сохранений
            if not hasattr(self, '_save_timer'):
                self._save_timer = None
            
            # Отменяем предыдущий таймер если есть
            if self._save_timer:
                self.root.after_cancel(self._save_timer)
            
            # Устанавливаем новый таймер на 1 секунду
            self._save_timer = self.root.after(1000, self._delayed_save)
        except:
            pass
    
    def _delayed_save(self):
        """Отложенное сохранение (вызывается через таймер)"""
        try:
            self.bot.update_settings()
            self.save_settings()
            self._save_timer = None
        except:
            pass
    
    def apply_settings(self):
        """Применить настройки"""
        self.bot.update_settings()
        # Автоматически сохраняем при применении
        self.save_settings()
        messagebox.showinfo("Настройки", "Настройки применены и сохранены!")
    
    def start_fishing(self):
        """Запустить рыбалку"""
        if not self.running:
            self.bot.update_settings()
            self.bot.start_fishing()
            self.running = True
            self.status_var.set("Рыбалка активна")
            self.start_button.config(state=tk.DISABLED)
            self.stop_button.config(state=tk.NORMAL)
    
    def stop_fishing(self):
        """Остановить рыбалку"""
        if self.running:
            self.bot.stop_fishing()
            self.running = False
            self.status_var.set("Остановлено")
            self.start_button.config(state=tk.NORMAL)
            self.stop_button.config(state=tk.DISABLED)
    
    def cleanup(self):
        """Очистка ресурсов"""
        # Скрываем все маркеры
        self.hide_all_markers()
        
        if hasattr(self, 'mouse_listener') and self.mouse_listener:
            try:
                self.mouse_listener.stop()
            except:
                pass
        if hasattr(self, 'patrol_listener') and self.patrol_listener:
            try:
                self.patrol_listener.stop()
            except:
                pass
        if hasattr(self, 'cast_listener') and self.cast_listener:
            try:
                self.cast_listener.stop()
            except:
                pass
    
    def run(self):
        """Запустить GUI"""
        # Обработка закрытия окна
        def on_closing():
            # Автоматически сохраняем настройки при выходе
            self.save_settings()
            
            if self.running:
                if messagebox.askokcancel("Выход", "Рыбалка активна. Остановить и выйти?"):
                    self.stop_fishing()
                    self.cleanup()
                    self.root.destroy()
            else:
                self.cleanup()
                self.root.destroy()
        
        self.root.protocol("WM_DELETE_WINDOW", on_closing)
        self.root.mainloop()


if __name__ == "__main__":
    app = FishBotGUI()
    app.run()



также доработай чтобі точки заброса настравились под координаті передвижения. чтобі я мог нажать на нужніе координаті и настроить точки для заброса, отредактировать точку переделать или удалить, также бот должен четко понимать на каких координатах он стоит, так как это 3д игра, и координаты привязываются к екрану а не к игре. возможно если будет как то рисовать виртуальную карту то будет понимать где какие координаты
