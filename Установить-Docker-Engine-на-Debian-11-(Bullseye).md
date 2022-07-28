Войдите в систему Debian 11, откройте терминал и выполните команду ниже, чтобы обновить индекс пакета.

> apt update

> apt install sudo

Теперь запустите команду ниже apt, чтобы установить зависимости докеров,

> apt install apt-transport-https ca-certificates curl gnupg lsb-release -y

# Настройте репозиторий Docker

> curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

Выполните команду ниже echo, чтобы настроить официальный репозиторий докеров.

> echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian 
>  $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null
  
# Установите Docker Engine

Выполните следующие команды apt для установки движка докеров:

> apt update

> apt -y install docker-ce docker-ce-cli containerd.io docker-compose-plugin

После успешной установки докера проверьте его версию и статус службы, запустив,

> docker version

Если служба докеров не запущена, попробуйте запустить ее службу с помощью следующей команды.

systemctl status docker
systemctl stop docker
systemctl enable docker
systemctl start docker

# Проверьте установку Docker

Чтобы развернуть контейнер hello-world, выполните команду ниже docker с помощью sudo

> docker run hello-world

# Разрешите локальному пользователю запускать команду Docker

Чтобы разрешить локальному пользователю запускать команды докеров без sudo, добавьте пользователя в группу докеров (вторичную группу) с помощью команды usermod .

> usermod -aG docker ain

# Установка Portainer

Portainer - графическая панель для управления docker контейнерами.
Создайте хранилище данных для Portainer:

> docker volume create portainer_data

Запустите контейнер c Portainer:

>docker run -d -p 8000:8000 -p 9443:9443 --name portainer \
>    --restart=always \
>    -v /var/run/docker.sock:/var/run/docker.sock \
>    -v portainer_data:/data \
>    portainer/portainer-ce:2.9.3


После запуска перейдите в браузере по адресу ip-сервера:9000, интерфейс предложит установить пароль администратора.
Далее выбираете расположение Docker на локальном сервере (Local) или на удаленном.
