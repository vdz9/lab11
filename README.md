### 1. Установка tmux, ngrok и настройка переменных окружения
```bash
sudo apt update
sudo apt install -y tmux
```
```bash
cd /tmp
wget https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-linux-amd64.tgz
tar -xvzf ngrok-v3-stable-linux-amd64.tgz
sudo mv ngrok /usr/local/bin/
ngrok --version
```
```bash
cd ~
mkdir -p install tmp
export HOME_PREFIX=`pwd`/install
echo $HOME_PREFIX
export USERNAME=`whoami`
echo $USERNAME
```

Результат: Установка tmux, ngrok и переменных окружения 

### 2. Авторизация ngrok

```bash
export NGROK_TOKEN=<3EMG*******************************>
ngrok authtoken ${NGROK_TOKEN}
```

Результат: Авторизация и сохранение токена ngrok в конфигурации

### 3. Запуск tmux сессии и создания туннеля 

```bash
tmux new -s session_with_group
ngrok tcp 22
```

Результат: Создание публичного TCP-туннеля порт доступен через 0.tcp.ngrok.io:XXXXX

```bash
Forwarding  tcp://0.tcp.ngrok.io:XXXXX -> localhost:22
```

### 4. Подключение второго участника

```bash
ssh vdz@0.tcp.ngrok.io -pXXXXX
tmux a -t session_with_group
```

Результат: Успешное подключение второго участника для совместной работы
