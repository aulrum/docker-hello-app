
# Настройка IPTABLES

## Включить маршрутизацию (обязательно)
```bash
echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-wireguard.conf
sudo sysctl --system
```

## INPUT — разрешаем сам туннель
```bash
sudo iptables -A INPUT -p udp --dport 51820 -j ACCEPT
```

## FORWARD — разрешаем трафик через туннель
```bash
sudo iptables -A FORWARD -i wg0 -j ACCEPT
sudo iptables -A FORWARD -o wg0 -j ACCEPT
```

## NAT (для выхода клиентов в интернет через сервер)
```bash
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```

# Минимальная конфигурация WireGuard (сервер)
```bash
sudo mkdir -p /etc/wireguard
sudo chmod 700 /etc/wireguard
```

### Ключи:
```bash
wg genkey | tee /etc/wireguard/server.key | wg pubkey > /etc/wireguard/server.pub
```

### /etc/wireguard/wg0.conf:
```
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = <SERVER_PRIVATE_KEY>
```

## Запуск WireGuard
```bash
sudo systemctl enable wg-quick@wg0
sudo systemctl start wg-quick@wg0
```

## Проверка:
```bash
wg
ip a show wg0
```


# Минимальный клиент (для проверки):
```
[Interface]
PrivateKey = <CLIENT_PRIVATE_KEY>
Address = 10.8.0.2/32
DNS = 1.1.1.1

[Peer]
PublicKey = <SERVER_PUBLIC_KEY>
Endpoint = <SERVER_IP>:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

# Контрольный чек-лист
```bash
iptables -L FORWARD -v -n
iptables -t nat -L -v -n
wg show
```


%%tt66YY

Pd-iX6bO5-
