# stm32

Proje: Joystick Kontrollü, Çok Kanallı PTZ Kamera Kumandası
Amaç: Bir klavye ile 1'den 6'ya kadar olan kameralardan birini seçmek ve seçili kamerayı analog bir joystick ile Pelco-D protokolü üzerinden kontrol etmek.

Adım 1: STM32CubeIDE Projesini Oluşturma ve Konfigürasyon
Yeni Proje Başlat:

STM32CubeIDE'yi açın.

File -> New -> STM32 Project seçeneğine tıklayın.

Açılan pencerede "MCU/MPU Selector" sekmesine gelin ve işlemcinizin tam adını yazın: STM32F103CBT6.

Listeden işlemciyi seçin ve Next'e tıklayın.

Projenize bir isim verin (örn: PTZ_Controller) ve Finish'e tıklayarak projeyi oluşturun. Proje açıldığında .ioc uzantılı konfigürasyon dosyası karşınıza gelecektir.

Temel Sistem Konfigürasyonu:

Soldaki menüden System Core -> SYS'e tıklayın.

Debug: Serial Wire seçeneğini seçin. Bu, programlama ve hata ayıklama için ST-Link kullanmanızı sağlar.

System Core -> RCC'ye tıklayın.

High Speed Clock (HSE): Crystal/Ceramic Resonator seçeneğini seçin. Bu, harici kristali saat kaynağı olarak kullanır.

Çevre Birimi (Peripheral) Konfigürasyonu:

Bu adımda, şemada belirlediğimiz pinleri CubeMX arayüzünde tek tek yapılandıracağız.

USART1 (RS485 Haberleşmesi için):

Soldaki menüden Connectivity -> USART1'i seçin.

Mode: Asynchronous olarak ayarlayın.

Parameter Settings:

Baud Rate: 38400 Bits/s

Word Length: 8 Bits (Parity dahil)

Parity: None

Stop Bits: 1

CubeMX, PA9'u USART1_TX, PA10'u USART1_RX olarak otomatik atayacaktır.

ADC1 (Joystick Okuma için):

ÖNEMLİ NOT: Şemalarınızda joystick'in tam olarak hangi pinlere bağlı olduğu görünmüyor. Bu rehberde, joystick X ekseninin PA6'ya, Y ekseninin ise PA7'ye bağlı olduğunu varsayacağım. Lütfen kendi şemanızdan bu pinleri doğrulayın ve gerekirse aşağıdaki seçimi değiştirin.

Soldaki menüden Analog -> ADC1'i seçin.

IN6 ve IN7'nin yanındaki kutucukları işaretleyerek iki kanalı aktif edin. Bu, PA6 ve PA7 pinlerini ADC pini olarak atayacaktır.

Parameter Settings:

Continuous Conversion Mode: Enabled (Sürekli ölçüm yapacak).

DMA Continuous Requests: Enabled (DMA'nın sürekli veri aktarmasını sağlayacak).

DMA Settings sekmesine geçin.

Add butonuna tıklayın ve ADC1'i seçin.

DMA ayarlarında Mode: Circular olarak seçilmelidir. Bu, ADC verilerinin sürekli olarak belirlediğimiz bir diziye yazılmasını sağlar.

GPIO Pinleri (Kontrol ve Girişler):

Sağdaki MCU pin haritasından pinleri tek tek bularak yapılandırın.

Çıkış (Output) Pinleri:

PA0 -> GPIO_Output. Üzerine sağ tıklayıp Enter User Label diyerek EN1 adını verin.

PA1 -> GPIO_Output. Etiket: EN2.

PA2 -> GPIO_Output. Etiket: EN3.

PA3 -> GPIO_Output. Etiket: EN4.

PA4 -> GPIO_Output. Etiket: EN5.

PA5 -> GPIO_Output. Etiket: EN6.

PA11 -> GPIO_Output. Etiket: RS485_DE.

Giriş (Input) Pinleri:

PB3, PB4, PB5, PB6, PB7, PA15, PC13, PC14, PC15 pinlerini bulun.

Her birine tıklayıp GPIO_Input olarak ayarlayın.

Bunlara da KEY_1, KEY_2 gibi anlamlı etiketler verebilirsiniz.

Kod Oluşturma:

Tüm konfigürasyonlar bittiğinde, Project -> Generate Code menüsüne tıklayın veya Alt+K yapın.

CubeMX, yaptığınız ayarlara göre tüm başlangıç kodlarını (main.c dahil) oluşturacaktır.

Adım 2: Uygulama Kodunu Yazma (main.c)
Şimdi Core/Src/main.c dosyasını açın ve /* USER CODE BEGIN ... */ ve /* USER CODE END ... */ yorum satırları arasına kendi kodlarımızı ekleyelim.

C

/* USER CODE BEGIN Includes */
#include <stdbool.h> // bool tipi için
/* USER CODE END Includes */

// ... Diğer kodlar ...

/* USER CODE BEGIN PV */
// --- Değişkenler ve Tanımlamalar ---

// ADC ve Joystick
uint32_t joystick_values[2]; // ADC'den gelen X ve Y değerleri [X, Y]
#define JOYSTICK_CENTER 2048 // 12-bit ADC için orta nokta (4096 / 2)
#define JOYSTICK_THRESHOLD 400 // Joystick'in hareket ettiğini anlamak için ölü bölge

// Pelco-D
uint8_t pelco_command[7];   // Gönderilecek 7 byte'lık Pelco-D paketi
uint8_t last_sent_cmd2 = 0xFF; // Son gönderilen komutu takip etmek için (gereksiz gönderimi engeller)

// Cihaz Kontrolü
uint8_t current_device_address = 1; // Başlangıçta 1. cihaz seçili
uint8_t last_checked_device = 1;

/* USER CODE END PV */

/* USER CODE BEGIN PFP */
// --- Fonksiyon Prototipleri ---
void Select_Device(uint8_t device_id);
void Send_Pelco_D_Command(uint8_t address, uint8_t cmd1, uint8_t cmd2, uint8_t pan_speed, uint8_t tilt_speed);
void Process_Keyboard(void);
void Process_Joystick_And_Send(void);
/* USER CODE END PFP */

// ... Diğer kodlar ...

int main(void)
{
  /* USER CODE BEGIN 1 */

  /* USER CODE END 1 */

  /* MCU Configuration--------------------------------------------------------*/
  HAL_Init();
  SystemClock_Config();

  /* USER CODE BEGIN SysInit */

  /* USER CODE END SysInit */

  /* Initialize all configured peripherals */
  MX_GPIO_Init();
  MX_USART1_UART_Init();
  MX_ADC1_Init();
  /* USER CODE BEGIN 2 */

  // ADC'yi DMA modunda kalıcı olarak başlat
  HAL_ADC_Start_DMA(&hadc1, (uint32_t*)joystick_values, 2);

  // Başlangıç olarak 1. cihazı seç
  Select_Device(current_device_address);

  /* USER CODE END 2 */

  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
  while (1)
  {
    Process_Keyboard(); // Klavye tuşlarını kontrol et ve cihaz seç
    Process_Joystick_And_Send(); // Joystick'i oku ve gerekirse komut gönder

    HAL_Delay(50); // Döngü gecikmesi
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }
  /* USER CODE END 3 */
}

// ... Diğer fonksiyonlar ...

/* USER CODE BEGIN 4 */

/**
  * @brief  Klavye pinlerini okur ve seçili cihazı günceller.
  */
void Process_Keyboard(void)
{
    // Not: Tuşların 'Active Low' (basıldığında 0V) olduğu varsayılmıştır.
    // Kendi devrenize göre HAL_GPIO_ReadPin'in karşılaştırmasını (GPIO_PIN_SET/RESET) değiştirin.
    if (HAL_GPIO_ReadPin(KEY_1_GPIO_Port, KEY_1_Pin) == GPIO_PIN_RESET) {
        current_device_address = 1;
    }
    // ... Diğer tuşlar için if blokları eklenecek ...
    // Örnek:
    // if (HAL_GPIO_ReadPin(KEY_2_GPIO_Port, KEY_2_Pin) == GPIO_PIN_RESET) {
    //     current_device_address = 2;
    // }

    // Eğer cihaz değiştiyse, switch'i güncelle
    if (current_device_address != last_checked_device) {
        Select_Device(current_device_address);
        last_checked_device = current_device_address;
    }
}


/**
  * @brief  Joystick'i okur, komut oluşturur ve sadece komut değiştiyse gönderir.
  */
void Process_Joystick_And_Send(void)
{
    uint32_t joy_x = joystick_values[0]; // ADC'den gelen X değeri
    uint32_t joy_y = joystick_values[1]; // ADC'den gelen Y değeri

    uint8_t command1 = 0x00;
    uint8_t command2 = 0x00;
    uint8_t pan_speed = 0x00;
    uint8_t tilt_speed = 0x00;

    // Pan (Yatay) Hareketi
    if (joy_x > JOYSTICK_CENTER + JOYSTICK_THRESHOLD) { // Sağ
        command2 |= 0x02;
        pan_speed = (joy_x - (JOYSTICK_CENTER + JOYSTICK_THRESHOLD)) / 60; // Hızı ayarla
        if(pan_speed > 0x3F) pan_speed = 0x3F;
    } else if (joy_x < JOYSTICK_CENTER - JOYSTICK_THRESHOLD) { // Sol
        command2 |= 0x04;
        pan_speed = ((JOYSTICK_CENTER - JOYSTICK_THRESHOLD) - joy_x) / 60;
        if(pan_speed > 0x3F) pan_speed = 0x3F;
    }

    // Tilt (Dikey) Hareketi
    if (joy_y > JOYSTICK_CENTER + JOYSTICK_THRESHOLD) { // Yukarı
        command2 |= 0x08;
        tilt_speed = (joy_y - (JOYSTICK_CENTER + JOYSTICK_THRESHOLD)) / 60;
        if(tilt_speed > 0x3F) tilt_speed = 0x3F;
    } else if (joy_y < JOYSTICK_CENTER - JOYSTICK_THRESHOLD) { // Aşağı
        command2 |= 0x10;
        tilt_speed = ((JOYSTICK_CENTER - JOYSTICK_THRESHOLD) - joy_y) / 60;
        if(tilt_speed > 0x3F) tilt_speed = 0x3F;
    }

    // Sadece komut değiştiyse gönder (sürekli aynı komutu yollamamak için)
    if(command2 != last_sent_cmd2) {
        Send_Pelco_D_Command(current_device_address, command1, command2, pan_speed, tilt_speed);
        last_sent_cmd2 = command2;
    }
}


/**
  * @brief  Belirtilen cihazı aktif etmek için CD4016 switch'lerini kontrol eder.
  */
void Select_Device(uint8_t device_id)
{
    // Önce tüm enable pinlerini LOW yaparak bütün hatları kapat
    HAL_GPIO_WritePin(GPIOA, EN1_Pin|EN2_Pin|EN3_Pin|EN4_Pin|EN5_Pin|EN6_Pin, GPIO_PIN_RESET);

    // Şimdi sadece istenen cihazın enable pinini HIGH yap
    switch(device_id)
    {
        case 1: HAL_GPIO_WritePin(EN1_GPIO_Port, EN1_Pin, GPIO_PIN_SET); break;
        case 2: HAL_GPIO_WritePin(EN2_GPIO_Port, EN2_Pin, GPIO_PIN_SET); break;
        case 3: HAL_GPIO_WritePin(EN3_GPIO_Port, EN3_Pin, GPIO_PIN_SET); break;
        case 4: HAL_GPIO_WritePin(EN4_GPIO_Port, EN4_Pin, GPIO_PIN_SET); break;
        case 5: HAL_GPIO_WritePin(EN5_GPIO_Port, EN5_Pin, GPIO_PIN_SET); break;
        case 6: HAL_GPIO_WritePin(EN6_GPIO_Port, EN6_Pin, GPIO_PIN_SET); break;
    }
}


/**
  * @brief  Pelco-D komut paketini oluşturur ve RS485 üzerinden gönderir.
  */
void Send_Pelco_D_Command(uint8_t address, uint8_t cmd1, uint8_t cmd2, uint8_t pan_speed, uint8_t tilt_speed)
{
    pelco_command[0] = 0xFF;    // Sync
    pelco_command[1] = address;
    pelco_command[2] = cmd1;
    pelco_command[3] = cmd2;
    pelco_command[4] = pan_speed;
    pelco_command[5] = tilt_speed;
    pelco_command[6] = (pelco_command[1] + pelco_command[2] + pelco_command[3] + pelco_command[4] + pelco_command[5]) % 256;

    // RS485 Transceiver'ı gönderme moduna al
    HAL_GPIO_WritePin(RS485_DE_GPIO_Port, RS485_DE_Pin, GPIO_PIN_SET);
    
    // Küçük bir gecikme transceiver'ın mod değiştirmesi için
    HAL_Delay(1); 

    // UART üzerinden 7 byte'lık veriyi gönder
    HAL_UART_Transmit(&huart1, pelco_command, 7, 100);

    // Gönderme bittikten sonra tekrar dinleme moduna al
    HAL_GPIO_WritePin(RS485_DE_GPIO_Port, RS485_DE_Pin, GPIO_PIN_RESET);
}

/* USER CODE END 4 */
