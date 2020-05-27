
Setup.bin - це образ файлової системи модуля ESP8266. Наповнення знаходиться у підпапці проекту *data*
Для створення і прошивки з  допомогою Arduino IDE необхідно встановити доповнення

Ось покрокова інструкція
https://www.instructables.com/id/Using-ESP8266-SPIFFS/

Якщо це для вас в новинку - спочатку потренуйтесь на прикладах із статті. Коли все стане зрозуміло - можна переходити безпосередньо до вашої задачі.

# Я хочу додати два додаткові параметри в настройки

Наприклад за основу візьмемо проект **ZAZ965A**. 

_Задача_: Добавимо йому опцію автоматичного відкривання дверей з допомогою сервопривода. Щоб знати яке положення сервоприводу відповідає закритому стану дверей, а яке відкритому - додамо два відповідні параметра.

## Вступ
Після підключення до Wemos через WIFI - вам стає доступна сторінка налаштувань за адресою *192.168.0.4*. Ця сторінка формується з допомогою web сервера, який запущений на чіпі. Коли ма заходимо на цю сторінку - першим кроком web сервер видає нам файл index.html. В ньому знаходяться порожні поля настройок. В кінці фалу запускається виклик скрипта який довантажує поля з чіпа.

Далі ми розберемо по кроках які зіни необхідно зробити, щоб наші налаштування правильно прогрузились, ми змогли їх відредагувати, записати та використати в адаптованій версії скетча.

## 1. Оголошення змінних у файлі SetupController.h
В цьому файлі знаходяться всі змінні які ми можемо налаштовувати, та функції з допомогою яким відбувається їх зчитування/запис
Для початку нас цікавить структура *ConfigStruct*
```
struct ConfigStruct {
...
}
```
Між фігурними дужками знаходяться поля які ми можемо налаштовувати.
Туди будемо додавати ті параметри, яких нам бракнуло.
Наприклад ми хочемо додати два параметра: мінімальне та максимальне положення сервоприводу дверей. Назви треба вибрати логічні, зрозумілі, тільки латинськими буквами. 

Поганий приклад <s>par1</s>, <s>par2</s>, <s>a</s>, <s>b</s>

Хороший приклад **door_open**, **door_close**

Добавляем в кінець структури _ConfigStruct_ (кінець структури там де закриваєтся фігурна дужка)

```javascript
struct ConfigStruct {
public:
	String ssid;
	String password;
	bool debug;

	int center;
	int max_left;
	int max_right;
	int stearing_linearity;

	int controller_type;
	int min_speed;
	int inertion;
	int potentiometer_linearity;

	int front_light_on;
	int high_light_on;
	int parking_light_on;
	int turn_light_on;
	int turn_light_limit;

	int wipers_speed1;
	int wipers_speed2;

	int stop_light_duration;

	int beep_freq;
	int beep_duration;
	int beep_interval;

	int battary;
	int battary_calibration;

	int drive_mode;

	int door_open;
	int door_close;
};
```

## 2. Добваляємо функціонал запису/зчитування наших параметрів (файл SetupController.cpp)
Процедура void `SetupController::loadConfig()` - відповідоє за зчитування конфігурації. 
### Алгоритм роботи `loadConfig()`. 
Якщо файл конфігурації не знайдено - то він створюється з типовими значеннями параметрів. Потім параметри зчитуються і заповнюються у структуру.
`if (!SPIFFS.exists("/config.json"))`  - перевірка наявності фалу. (! - означає НІ).
Тобто, якщо файл не існує то код всередині `IF` - створить його.

Добавляємо  туди наші параметри таким же чином як і решта існуючих параметрів. Немає значення в якій послідовності вказувати параметри, головне вказати їх між викликом функцій `cfg.beginObject();` та `cfg.endObject();`

```javascript
cfg.beginObject();
cfg.AddValue("ssid", "ZAZ965A");
cfg.AddValue("password", "12345678");
cfg.AddValue("mode", "debug");
//здеь гдето добавлять...
cfg.AddValue("door_open", "20");
cfg.AddValue("door_close", "80");
cfg.endObject();
```

Далі по тексту  (за межами IF) додаємо код зчитування параметра. Тут також діємо за прикладом вже існуючих параметрів.

```javascript
this->cfg->wipers_speed1 = cfg.getInt("wipers_speed1");
this->cfg->wipers_speed2 = cfg.getInt("wipers_speed2");
//десь тут можна...
this->cfg->door_open= cfg.getInt("door_open");
this->cfg->door_close= cfg.getInt("door_close");
```

## 3. Добавляємо параметри у функцію записування. `printConfig`

Тут також діємо за прикладом вже існуючих параметрів.

```javascript
void SetupController::printConfig(JsonString * out, bool battary)
{
	out->beginObject();
	out->AddValue("ssid", cfg->ssid);
	out->AddValue("password", cfg->password);
//Десь тут можна...
        out->AddValue("door_open", cfg->door_open);
        out->AddValue("door_close", cfg->door_close);
}
```
## 4. Добавляємо параметри у функцію обробки кнопки Save на сторінці інтерфейсу.

```javascript
void SetupController::Setup_Post()
{
  if (webServer.hasArg("ssid")) { setupController.cfg->ssid = webServer.arg("ssid"); }
  if (webServer.hasArg("password")) { setupController.cfg->password = webServer.arg("password"); }
  //Десь тут можна...
  if (webServer.hasArg("door_open")) { setupController.cfg->door_open= webServer.arg("door_open").toInt(); }
  if (webServer.hasArg("door_close")) { setupController.cfg->door_close= webServer.arg("door_close").toInt(); }
}
```

## 5. Фінішна пряма `index.html`
Під кінець - необхідно додати порожні поля на сторінку інтерфейсу.
Для цього відкриваємо файл data/index.html і додаємо поля з такою ж назвою як у параметрів (велика/мала буква має значення).

Можна скопіювати схожий по функціоналу блок і просто виправити назви полів.

Наприклад у поданому нижче прикладі - я зкопіював налаштування сервоприводу руля і виправ назви.

```javascript
  <h2>Door</h2>
  <div class="form-group">
    <label>Open</label>
    <div class="input-group">
      <input type="number" maxlength="5" name="door_open" class="form-control" 
             step="1" min="0" max="180" required="required" />
      <div class="input-group-append">
        <span class="input-group-text">0<sup>o</sup>..180<sup>o</sup></span>
      </div>
    </div>
  </div>

  <div class="form-group">
    <label>Close</label>
    <div class="input-group">
      <input type="number" maxlength="5" name="door_close" class="form-control" 
             step="1" min="0" max="180" required="required" />
      <div class="input-group-append">
        <span class="input-group-text">0<sup>o</sup>..180<sup>o</sup></span>
      </div>
    </div>
  </div>
```


От і все. Можна прошивати новою прошивкою.

І після цього завантажувати setup.bin (в Aruino IDE ця функція буде мати назву ESP8266 Sketch Data Upload)

