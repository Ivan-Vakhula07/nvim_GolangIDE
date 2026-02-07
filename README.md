# nvim_GolangIDE



This Neovim configuration is specifically crafted for efficient development in Golang, with a focus on utilizing the latest plugins and modern tooling.

The setup includes:

Code autocompletion, syntax highlighting, integrated snippets, and testing frameworks.

Intelligent hints and automation for Golang programming, along with full support for Golang templates.

Integration of Neovim extensions and Visual Studio Code enhancements for an improved development experience.

Built-in support for interaction with Kubernetes and Helm, enabling seamless infrastructure and DevOps workflows.

Custom configurations tailored for editing various DevOps-related files, such as Jenkinsfiles, GitLab CI/CD pipelines, and Ansible playbooks and roles.

Key features:


Optimized for use with the i3 Tiling Window Manager to maximize productivity and streamline the development environment.

The idea of ​​creating it emerged based on making your own custom version that would be extremely easy, adaptable to changes at will regarding situations and technologies, and provide something new in open source.

# -----


Ця версія конфігурації Neovim спеціально створена для ефективної роботи з мовою Golang, з акцентом на використання найновіших плагінів та сучасних інструментів.

Конфігурація включає:

Автодоповнення коду, підсвічування синтаксису, інтеграцію сніпетів та системи тестування.

Підказки та автоматизацію для програмування на Golang, а також роботу з Golang templates.

Інтеграцію доповнень Neovim і розширень із Visual Studio Code для ще кращого середовища розробки.

Підтримку взаємодії з Kubernetes та Helm, що дозволяє ефективно працювати з інфраструктурними проєктами.

Спеціальні налаштування для роботи з файлами DevOps-спрямування, такими як Jenkinsfiles,  GitLab CI/CD, а також плейбуки та ролі Ansible.

Особливості:


Конфігурація оптимізована для роботи в середовищі з використанням i3 Tiling Window Manager для максимальної продуктивності та зручності.

ідея створення   появилася на основі  зробити свій кастомний варіант який був би надзвичайно легким , піддавався змінам по бажанню відносно ситуацій та технологій , та надати щось нове в опенсорс. 

# ---



plugins.vim is main file for provision neovim components

```
~/.config/nvim
 $ ls
autoload  coc-settings.json  init.vim  lua  plugin_config  snippets  vim-plug

~/.config/nvim/snippets)
 └> $ tree
.
├── go.json
├── golang2_snippets
│   ├── go.lua
│   └── init.lua
└── golang_snippets
    ├── go.lua
    └── init.lua

```


Here’s what each folder or file is for:

| Name                  | Description |
|-----------------------|-------------|
| `autoload/`           | Traditional Vim folder for autoload functions or plugins (used by some plugin managers like vim-plug). |
| `coc-settings.json`   | Settings for the `coc.nvim` plugin — a VSCode-style language server/client for Neovim. |
| `init.vim`            | Your main Neovim config file (written in VimScript). |
| `lua/`                | Where you can store Lua modules or configuration if you use Lua-based plugins or config. |
| `plugin_config/`      | Often used to keep plugin configurations separated by file — e.g., one file per plugin. |
| `snippets/`           | Folder for code snippets, used by plugins like `UltiSnips`, `LuaSnip`, `coc-snippets`, etc. |
| `vim-plug/`           | Likely contains `plugins.vim`, where your `Plug` declarations live (plugin manager config). |

---

## 🔧 Example of how it all connects

If you're using a hybrid config (VimScript + Lua), you might have something like this:

### `init.vim`:
```vim
source $HOME/.config/nvim/vim-plug/plugins.vim
lua require('myconfig')  " loads lua/myconfig.lua
```

### `lua/myconfig.lua`:
```lua
require("plugin_config.gitsigns")
require("plugin_config.gh")
```

---

![working with autocomplite code](screenshot_1.png)

![Working with autocomplite code](screenshot_2.png)

![show tree of project](screenshot_3.png)

![golang-lint and other tools show problems](screenshot_4.png)

![get snippets slice code golang](screenshot_5.png)

![snippets wfrom directory golang2_snippets and golang_snippets](screenshot_6.png)

![working with Telescope in nvim](screenshot_7.png)

![working with modules](screenshot_8.png)

![automatically show with lines suitable borders of code](screenshot_9.png)

![working with modules](screenshot_10.png)

![dinamical lines and autoshow](screenshot_11.png)

![dinamical lines and autoshow ](screenshot_12.png)

![show config plugin in nvim ](screenshot_13.png)

![open K9s  ](screenshot_14.png)

![search file in different ways  ](screenshot_15.png)

![git files  ](screenshot_16.png)

![git branch  ](screenshot_17.png)

![1 step to see log in pods  ](screenshot_18.png)

![2 step to see log in pods  ](screenshot_19.png)

![3 step to see log in pods  ](screenshot_20.png)

![4 step to see log in pods  ](screenshot_21.png)

![to see the commits change   ](screenshot_22.png)

![buffer   ](screenshot_23.png)

![configuration for golang autocomplite and tests  ](screenshot_24.png)

![example of work with kubernetes controllers in nvim  ](screenshot_25.png)

![makefile  ](screenshot_26.png)

![helm charts and helpers   ](screenshot_27.png)


![helm charts in buffers   ](screenshot_28.png)

![helm charts in two terminals with configuration i3    ](screenshot_29.png)

![golang templates   ](screenshot_30.png)

![combine I3 with coding, K9s and search file as example ](screenshot_31.png)

![combine I3 with git commits and K9s  as example ](screenshot_32.png)

![buffers for working with golang function ](screenshot_33.png)

![buffers for working with golang main function ](screenshot_34.png)

![buffers for search file ](screenshot_35.png)

![describtion file and possibility to open  ](screenshot_36.png)




 `LEETCODE_SESSION` и `csrftoken` з cookies на сайте LeetCode:

---

## 🔍 Кроки отримання `LEETCODE_SESSION` і `csrftoken`:

### ✅ Вариант 1: Через інструменти розробника браузера (ручний способ)

1. **Відкрий [leetcode.com](https://leetcode.com)** і знайди свій аккаунт.
2. Нажми `F12` чи `Ctrl+Shift+I`, щоб відкрити інструменти разробника.
3. Перейди у вкладку **Application** (в Chrome) или **Хранилище > Cookies** (в Firefox).
4. Зліва найди раздел **Cookies → [https://leetcode.com](https://leetcode.com)**
5. В таблице знайди речення:

   * `LEETCODE_SESSION`
   * `csrftoken`
6. Скопіюй **значения** (Value) из этих строк.

---

### ✅ Вариант 2: через розширення браузера(проще)

####  **Chrome**:

1. Установи [EditThisCookie](https://chrome.google.com/webstore/detail/editthiscookie/fngmhnnpilhplaeedifhccceomclgfbg)
2. Перейди на [leetcode.com](https://leetcode.com) и нажми на иконку EditThisCookie.
3. Найди:

   * `LEETCODE_SESSION`
   * `csrftoken`
4. Скопіюй їх значення.

---

После того встав значення в файл `~/.leetcode/leetcode.config.json` вот так:

```json
{
  "cookies": {
    "LEETCODE_SESSION": "скопійоване значення",
    "csrftoken": "скопійоване значення"
  },
  "leetcode_base_url": "https://leetcode.com",
  "user": {
    "username": "mehanic2000"
  }
}
```

Щоб інтегрувати Exercism с Neovim і працювати  над задачами прямо в редакторе, можна використовувати плагін  [exercism.nvim](https://github.com/2KAbhishek/exercism.nvim). Цей плагін предоставляє команди і привязки клавіш для управління вправами  Exercism безпосередньо из Neovim.([GitHub][1])

---

### ⚙️ Вимоги


1. **Установлений і налаштований  Exercism CLI**:

   * Скачайте и установіть Exercism CLI с офіційного сайту.
   * далі:

     ```bash
     exercism configure --token=<your-api-token>
     ```

2. **Установлены зависимости Neovim**:

   * Плагіни:

     * [`utils.nvim`](https://github.com/2KAbhishek/utils.nvim) — для додаткових функцій.
     * [`termim.nvim`](https://github.com/2KAbhishek/termim.nvim) — для підтримкт термінала (опційно).

---

### 📦 Налаштування плагина

Якщо ви використовуєте [lazy.nvim](https://github.com/folke/lazy.nvim), добавьте следующий блок в вашу конфигурацию:([Reddit][2])

```lua
{
  '2kabhishek/exercism.nvim',
  cmd = {
    'ExercismLanguages',
    'ExercismList',
    'ExercismSubmit',
    'ExercismTest',
  },
  keys = {
    '<leader>exa',
    '<leader>exl',
    '<leader>exs',
    '<leader>ext',
  },
  dependencies = {
    '2kabhishek/utils.nvim',
    '2kabhishek/termim.nvim',
  },
  opts = {
    exercism_workspace = '~/exercism',
    default_language = 'go',
    add_default_keybindings = true,
    icons = {
      concept = '',
      practice = '',
    },
  },
}
```


Переконайтеся, що ви також встановили і налаштували залежності  `utils.nvim` и `termim.nvim`

---

### 🛠️ Использование


* `:ExercismLanguages` — список доступних мов.
* `:ExercismList [язык]` — список вправ певної мови.
* `:ExercismTest` — запуск тестів для вправи.
* `:ExercismSubmit` — відправка рішенням

---

### 💡 Дополнительные советы

* Для улучшенного опыта рекомендуется использовать [tmux-tea](https://github.com/2kabhishek/tmux-tea), который позволяет запускать каждое упражнение в отдельной сессии tmux.
* Убедитесь, что ваш рабочий каталог Exercism (`exercism_workspace`) соответствует настройкам CLI.([GitHub][1])

```bash
exercism configure --token=ВАШ_ТОКЕН
```

используется для **настройки вашего CLI-клиента `exercism`**, чтобы он мог аутентифицироваться на сайте [exercism.org](https://exercism.org).

---

### 🔑 Где взять токен?

1. Перейдите на [https://exercism.org/settings/api\_cli](https://exercism.org/settings/api_cli)
2. Скопируйте **"API Key"**
3. Выполните в терминале:

```bash
exercism configure --token=ВАШ_СКОПИРОВАННЫЙ_ТОКЕН
```

---

### ⚙️ Что произойдёт?

Это создаст или обновит файл конфигурации `~/.config/exercism/user.json`, содержащий:

```json
{
  "token": "ваш-токен",
  "workspace": "/home/you/exercism",
  "api": "https://api.exercism.org/v2"
}
```

---

### ✅ После этого вы можете:

* Загружать задачи: `exercism download --exercise=hello-world --track=go`
* Решать их прямо в `nvim`
* Использовать `:ExercismTest`, `:ExercismSubmit` и т.д.

Хочешь, чтобы я проверил корректность локальной установки?


Отлично! 🎉 Вы успешно загрузили упражнение `hello-world` из трека **Go** в ваш каталог Exercism.

Теперь вы можете:

### ✅ Открыть задание в Neovim:

```bash
nvim ~/exercism/go/hello-world
```

Или, если вы используете NERDTree:

```vim
:NERDTree ~/exercism/go/hello-world
```

### 🧠 Что дальше:

Всередині директорії `hello-world` обычно будет:

* Файл `hello_world.go` — ваш код.
* Файл `hello_world_test.go` — тести, які повинні пройти.
* `README.md` — опис завдання.

### 🚀 Полезные команды (если `exercism.nvim` настроен):

* `:ExercismTest` — запустить тесты для текущего упражнения.
* `:ExercismSubmit` — отправить решение после завершения.

приклад на `hello-world` на Go?


┌────(mehanic (84.146.19.253) [No SSH] [No VPN] [🔹 no_active_playbook] [ansible_core:2.18.5])────(~)
 └> $ exercism configure

You have configured the Exercism command-line client:

Config dir:                       /../../.config/exercism
Token:         (-t, --token)      f515b07e-557f-429a-ad89-4c31b5f5e254
Workspace:     (-w, --workspace)  /../../exercism
API Base URL:  (-a, --api)        https://api.exercism.org/v1


┌────(mehanic (84.146.19.253) [No SSH] [No VPN] [🔹 no_active_playbook] [ansible_core:2.18.5])────(~)
 └> $ exercism download --track=go --exercise=hello-world

Downloaded to
/../../exercism/go/hello-world

┌────(mehanic (84.146.19.253) [No SSH] [No VPN] [🔹 no_active_playbook] [ansible_core:2.18.5])────(~)
 └> $ cd /../../exercism/

┌────(mehanic (84.146.19.253) [No SSH] [No VPN] [🔹 no_active_playbook] [ansible_core:2.18.5])────(~/exercism)
 └> $ ls
go

┌────(mehanic (84.146.19.253) [No SSH] [No VPN] [🔹 no_active_playbook] [ansible_core:2.18.5])────(~/exercism)
 └> $ cd go/

┌────(mehanic (84.146.19.253) [No SSH] [No VPN] [🔹 no_active_playbook] [ansible_core:2.18.5])────(~/exercism/go)
 └> $ ls
hello-world


Когда вы выполните `:ExercismSubmit`, произойдёт следующее:

---

### ✅ Что происходит после `:ExercismSubmit`:

1. **Ваш файл с решением отправляется на сервер Exercism.**
2. Вы увидите сообщение вроде:

   ```
   Your solution was submitted successfully!
   View it at: https://exercism.org/tracks/go/exercises/hello-world/solutions/your-username
   ```
3. Exercism може дати вам:

   * **отзыв от ментора** (если трек менторируемый),
   * **автоматический фидбек** (если нет менторов),
   * **возможность двигаться дальше к следующему упражнению.**

---

### 🧭 Как перейти к следующему упражнению:

Вариант 1 — **через сайт**
Зайдите на [exercism.org](https://exercism.org), откройте трек Go — и продолжите следующий уровень (кнопка "Next Exercise").

Вариант 2 — **в Neovim с `exercism.nvim`**
Выполните:

```vim
:ExercismList
```

