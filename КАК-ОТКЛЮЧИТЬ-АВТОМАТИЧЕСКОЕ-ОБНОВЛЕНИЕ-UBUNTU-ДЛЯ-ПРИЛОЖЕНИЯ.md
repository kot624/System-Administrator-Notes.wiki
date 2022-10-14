## sudo nano /etc/apt/apt.conf.d/50unattended-upgrades

Можно отключить автоматическое обновление Ubuntu только для определённых программ, добавив имена их пакетов в секцию:
**Unattended-Upgrade::Package-Blacklist**.

`Unattended-Upgrade::Package-Blacklist { `

`"vim"; `

`"libc6"; `

`};`