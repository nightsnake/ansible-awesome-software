# Awesome Software Ansible role

Ansible роль для установки репозиториев и программного обеспечения на системы семейств Debian и Red Hat.

Роль оптимизирована для автоматизации настройки рабочей станции с поддержкой формата deb822, установкой DEB-пакетов по URL, управлением YUM/DNF репозиториями и интеллектуальным определением типа системы.


## Поддерживаемые дистрибутивы

Debian-семейство
| Дистрибутив | Версии | Кодовые имена |
|---|---|---|
| Ubuntu | 22.04, 24.04, 26.04 | Jammy, Noble, Wily |
| Debian | 12, 13 | Bookworm, Trixie |
| Linux Mint | 21.3, 22, 22.3 | Virginia, Wilma, Zena |

Red Hat-семейство
| Дистрибутив | Версии | Примечания |
|---|---|---|
| Red Hat Enterprise Linux | 8, 9 | Поддержка через факт ansible_os_family |
| CentOS | 7, 8, 9 | Включая Stream версии |
| Rocky Linux | 8, 9 | Полная совместимость с RHEL |
| AlmaLinux | 8, 9 | Полная совместимость с RHEL |


## Возможности

- Автоматическое определение версии дистрибутива (Ubuntu | Noble | 24.04)
- Автоматическое определение типа системы (виртуальная машина/контейнер/bare metal)
- Автоматическая установка qemu-guest-agent на виртуальные машины
- Управление репозиториями с опцией удаления всех текущих
- Поддержка RHEL-репозиториев (YUM/DNF) через файлы .repo
- Поддержка формата deb822 (.sources) наряду с legacy форматом (.list) для Debian
- Установка репозиториев через DEB-пакет по прямой ссылке
- Конвертация существующих репозиториев в deb822
- Установка пакетов группами (base/system/desktop/multimedia/network) за один вызов пакетного менеджера
- Опция обновления всех пакетов (apt_upgrade) с выбором стратегии
- Теги для выборочного выполнения задач (awesome_repo, awesome_pkg_install)
- Режим отладки для диагностики проблем


## Переменные

### Основные настройки
| Переменная | Тип | Значение по умолчанию | Описание |
|---|---|---|---|
| awesome_debug | bool | false | Включить подробный вывод отладки |
| awesome_remove_all_repos | bool | false | Удалить все существующие репозитории перед добавлением новых |
| awesome_convert_to_deb822 | bool | false | Конвертировать существующие репозитории в формат deb822 (только Debian) |
| awesome_install_qemu_agent | bool | true | Установить qemu-guest-agent на виртуальные машины |
| apt_upgrade | string/bool | false | Обновить все пакеты (true/false/dist/full/safe) |
| apt_autoremove | bool | false | Автоматически удалять ненужные зависимости |
| apt_cache_valid_time | int | 3600 | Время кэширования apt в секундах |

### Списки пакетов
Роль разбивает пакеты на логические группы для оптимизированной установки. Для RHEL-систем имена пакетов автоматически адаптируются.
| Переменная | Описание | Примеры пакетов (Debian/RHEL) |
|---|---|---|
| default_awesome_package_list_base | Базовые системные пакеты | curl, wget, git, vim, htop |
| default_awesome_package_list_system | Системные утилиты | build-essential / "Development Tools", dkms, ssh |
| default_awesome_package_list_desktop | Приложения для рабочего стола | firefox, thunderbird, vlc |
| default_awesome_package_list_multimedia | Мультимедиа пакеты | ffmpeg, audacity, gstreamer |
| default_awesome_package_list_network | Сетевые утилиты | nmap, wireshark, openvpn |

Для каждого списка есть соответствующая кастомная переменная:
- custom_awesome_package_list_base
- custom_awesome_package_list_system
- custom_awesome_package_list_desktop
- custom_awesome_package_list_multimedia
- custom_awesome_package_list_network

### Управление репозиториями

#### Debian-семейство
Роль автоматически добавляет стандартные репозитории для вашего дистрибутива:
- Debian: main, security, updates
- Ubuntu: main, restricted, universe, multiverse, updates, backports, security
- Linux Mint: репозитории Mint + базовые репозитории Ubuntu
Дефолтные репозитории записываются в файл /etc/apt/sources.list.d/дистрибутив.list.

#### Red Hat-семейство
Для RHEL-систем роль может управлять репозиториями через пользовательские списки. Стандартные репозитории (BaseOS, AppStream, EPEL) можно добавить вручную через переменные.

#### Пользовательские репозитории
| Переменная | Тип | Описание |
|---|---|---|
| custom_awesome_repo_list | list | Пользовательские репозитории в одном из форматов |

Формат для Debian (LEGACY): создаётся файл .list
Поля:
- repo (обязательное): строка с описанием репозитория (deb-строка или ppa:имя)
- file (обязательное): имя файла без расширения

```yml
 - repo: "deb http://deb.debian.org/debian trixie main contrib non-free" 
   file: "debian_main"
```

Формат для Debian (DEB822): создаётся файл .sources
Поля:
- name (обязательное): имя файла без расширения
- type: тип репозитория, обычно 'deb'
- uris (обязательное): URI репозитория
- suites (обязательное): кодовое имя релиза
- components (обязательное): список компонентов
- signed_by: путь к ключу GPG
- architectures: список архитектур

```yaml 
- name: "zabbix" 
  type: "deb" 
  uris: "https://repo.zabbix.com/zabbix/7.0/debian/" 
  suites: "trixie" 
  components: ["main"] 
```

Формат для RHEL (YUM/DNF): создаётся файл .repo
Поля:
- id (обязательное): уникальный идентификатор репозитория
- name (обязательное): название репозитория
- baseurl (обязательное): URL репозитория
- enabled (опциональное): включен ли репозиторий (1/0)
- gpgcheck (опциональное): проверка GPG (1/0)
- gpgkey (опциональное): URL ключа GPG

```yaml
 - id: "epel"
   name: "EPEL for RHEL 9" 
   baseurl: "https://download.fedoraproject.org/pub/epel/9/Everything/x86_64/" 
   enabled: 1 
   gpgcheck: 1 
   gpgkey: "https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9" 
```

Универсальный формат (DEB-пакет по ссылке): только для Debian
Поля:
- url (обязательное): прямая ссылка на DEB-пакет с репозиторием

```yaml 
 - url: "https://packages.microsoft.com/config/debian/12/packages-microsoft-prod.deb" 
```


## Автоматическое определение типа системы
Роль автоматически определяет, где запущена система, используя факты Ansible:
| Тип системы | Определение | Действие роли |
|---|---|---|
| Виртуальная машина | KVM, Xen, VMware, VirtualBox и др. | Устанавливает и запускает qemu-guest-agent |
| Контейнер | Docker, LXC, LXD, Podman | Пропускает установку агента |
| Bare metal | Физический сервер/ПК | Пропускает установку агента |


## Автоматически определяемые факты
Роль автоматически определяет следующие факты о дистрибутиве для всех поддерживаемых систем:
```distro_name: "Debian" # Имя дистрибутива 
   distro_version: "13.4" # Полная версия 
   distro_major_version: "13" # Мажорная версия 
   distro_release: "trixie" # Кодовое имя релиза (или версия для RHEL) 
   distro_codename: "trixie" # Псевдоним (для обратной совместимости) 
   distro_display: "Debian 13 (Trixie)" # Человекочитаемое представление 
   distro_family: "Debian" # Семейство ОС (Debian/RedHat) 
   distro_base: "Debian" # Базовая ОС (для производных) 
   distro_normalized_version: "13" # Нормализованная версия (без минорной)
```

Дополнительные факты о виртуализации:
```system_virt_type: "kvm" # Тип виртуализации
   system_virt_role: "guest" # Роль (guest/host)
   is_virtual_machine: true # Флаг виртуальной машины
   is_container: false # Флаг контейнера
```


## Примеры плейбуков

### Базовое использование
```yaml
 ---
 - name: Setup workstation with awesome software
   hosts: all
   become: yes
   gather_facts: yes
   roles:
   - ansible-awesome-software
```

### Расширенная настройка с кастомными пакетами и репозиториями
```yaml
 ---
 - name: Advanced workstation setup
   hosts: workstations
   become: yes
   gather_facts: yes
   vars:
     awesome_remove_all_repos: false
     awesome_convert_to_deb822: true
     apt_upgrade: full
     apt_autoremove: true
     custom_awesome_package_list_base:
     - tmux
     - zsh
     - fzf
     custom_awesome_package_list_desktop:
     - chromium-browser
     custom_awesome_repo_list:
     - repo: "ppa:fish-shell/release-3"
       file: "fish"
     - name: "zabbix"
       type: "deb"
       uris: "https://repo.zabbix.com/zabbix/7.0/debian/"
       suites: "{{ ansible_distribution_release }}"
       components: ["main"]
   roles:
   - ansible-awesome-software 
```

### Пример для RHEL-системы (Rocky Linux 9)
```yaml
 ---
 - name: Setup RHEL-based workstation
   hosts: rockylinux
   become: yes
   gather_facts: yes
   vars: 
    custom_awesome_repo_list:
     - id: "epel"
       name: "EPEL for RHEL 9"
       baseurl: "https://download.fedoraproject.org/pub/epel/9/Everything/x86_64/"
       enabled: 1
       gpgcheck: 1
       gpgkey: "https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9"
    custom_awesome_package_list_base:
     - htop
     - git
     - vim-enhanced
   roles: 
    - ansible-awesome-software
```

### Только управление репозиториями
```yaml
 ---
 - name: Configure repositories only
   hosts: all
   become: yes
   gather_facts: yes
   vars: 
    awesome_remove_all_repos: true
    custom_awesome_repo_list:
     - repo: "deb http://archive.ubuntu.com/ubuntu noble main restricted universe multiverse"
       file: "ubuntu_main"
   roles:
    - ansible-awesome-software
   tags: awesome_repo
```

### Только установка пакетов
```yaml
 --- 
  - name: Install packages only 
    hosts: all 
    become: yes 
    gather_facts: yes 
    vars: 
      custom_awesome_package_list_desktop:
       - firefox
       - thunderbird 
    roles:
      - ansible-awesome-software 
    tags: awesome_pkg_install
```

## Использование тегов
| Тег | Описание |
|---|---|
| awesome_repo | Выполнить только задачи управления репозиториями |
| awesome_pkg_install | Выполнить только установку пакетов |
| repos | Алиас для awesome_repo |
| packages | Алиас для awesome_pkg_install |

Пример:
```bash
  ansible-playbook main.yml --tags awesome_pkg_install 
  ansible-playbook main.yml --tags repos 
```


## Требования
- Ansible >= 2.25 (для полной поддержки deb822)
- Python >= 3.8 на целевой системе
- Для Debian-систем: python3-apt (устанавливается автоматически)
- Для RHEL-систем: модуль ansible.builtin.yum_repository (встроен в Ansible)

## Лицензия
MIT

## Автор
nightsnake

## Поддержка
Для багов и предложений создавайте issue на GitHub