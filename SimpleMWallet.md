### SimpleModularWallet

[SimpleModularWallet](https://github.com/AmxxModularEcosystem/ModularWallet/blob/master/amxmodx/scripting/include/SimpleMWallet.inc) предоставляет набор функций, упрощающих использование валюты в тех случаях, когда валюта определяется глобально для всего плагина.

### Начало использования

Для начала использования SMW необходимо подключить инклюды MWallet и самого SMW. При инициализации Вашего плагина вызвать инициализацию MWallet, после чего при помощи функции `SMW_SetCurrencyByName` установить глобальную для Вашего плагина валюту по её названию.

```pawn
#include <amxmodx>
#include <ModularWallet>
#include <SimpleMWallet>

public plugin_init() {
    register_plugin("SimpleModularWallet usage", "example", "ArKaNeMaN");
    MWallet_Init(); // Инициализация MWallet
    SMW_SetCurrencyByName("GameMoney"); // Установка глобальной для плагина валюты по её названию
}
```

В случае, если указанная валюта не будет найдена, функция выбросит соответствующую ошибку в консоль. Если при этом необходимо приостановить работу плагина, можно передать вторым параметром `true`, тогда функция выбросит ошибку через `set_fail_state`.

### Операции с валютой

После установки используемой валюты можно проводить с ней нужные Вам операции. SMW дублирует все функции для использования валюты, но с заметно более короткими названиями:

- `MWallet_Currency_Get` -> `SMW_Get`
- `MWallet_Currency_Set` -> `SMW_Set`
- `MWallet_Currency_Debit` -> `SMW_Debit`
- `MWallet_Currency_IsEnough` -> `SMW_IsEnough`
- `MWallet_Currency_Credit` -> `SMW_Credit`
- `MWallet_Currency_Format` -> `SMW_Format`
- `MWallet_Currency_Fmt` -> `SMW_Fmt`
- `MWallet_Currency_AccFormat` -> `SMW_AccFormat`
- `MWallet_Currency_AccFmt` -> `SMW_AccFmt`

Кроме более коротки названий функции SMW имеют немного изменённый набор параметров. Во всех оригинальных функциях параметр `T_Currency:iCurrency` идёт первым, а в функциях SMW он перемещён в самый конец и является необязательным. Если параметр `iCurrency` не указан, то для проведения операции будет использована ранее глобально установленная валюта.

Такой формат функций позволяет значительно сократить код в тех случаях, когда SMW применим.

### Валюта в кваре

_Экспериментальная функция!_

SMW позволяет в одну строку подключить валюту из квара с поддержкой её изменения "на ходу". Для исползования данного функционала необходимо подключить соответствующих инклюд - `SimpleMWallet/Cvar`.

Ниже приведён пример подключения квара к SMW.

```pawn
#include <amxmodx>
#include <ModularWallet>
#include <SimpleMWallet>
#include <SimpleMWallet/Cvar>

public plugin_init() {
    register_plugin("SimpleModularWallet/Cvar usage", "example", "ArKaNeMaN");
    MWallet_Init(); // Инициализация MWallet
    SMW_Cvar("exmpale_cvar_name", "GameMoney");
}
```