## Удаляем пакеты которые могут вызвать конфликты при установке docker

`for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do sudo apt-get remove $pkg; done`

Обновляем список доступных пакетов **apt**, и устанавливаем пакеты для предоставления **apt** возможность работы с пакетами через **HTTPS**:

`sudo apt-get update`<br>
`sudo apt-get install ca-certificates curl gnupg`<br>

Добавляем официальные GPG ключи docker:<br>
`sudo install -m 0755 -d /etc/apt/keyrings`<br>
`curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg`<br>
`sudo chmod a+r /etc/apt/keyrings/docker.gpg`<br>