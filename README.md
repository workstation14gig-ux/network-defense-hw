# Домашнее задание к занятию "Защита сети" - Дорофеев Максим

Методичка: https://github.com/netology-code/sdb-homeworks/blob/main/13-03.md

Лаба в VMware, сеть VMnet8 192.168.114.0/24, шлюз 192.168.114.2.

- target (защищаемая): net-defense-target, 192.168.114.130, ens33
- check (проверочная): net-defense-check, 192.168.114.20, ens33

На check сначала apt не ходил. Оказалось, DHCP кроме .20 выдал ещё .130 (как у target). В netplan оставил статический 192.168.114.20/24 и gateway/DNS 192.168.114.2. После этого ping 8.8.8.8 и apt update заработали.

## Подготовка

На target поставил Suricata. В /etc/suricata/suricata.yaml eth0 поменял на ens33.

```bash
sudo apt install -y suricata
sudo suricata-update
sudo sed -i 's/interface: eth0/interface: ens33/' /etc/suricata/suricata.yaml
sudo systemctl enable --now suricata
sudo systemctl status suricata --no-pager
```

![Suricata](img/suricata-status.png)

Fail2Ban тоже поставил, jail sshd включил через jail.d:

```bash
sudo apt install -y fail2ban
sudo mkdir -p /etc/fail2ban/jail.d
sudo tee /etc/fail2ban/jail.d/sshd.local <<'EOF'
[sshd]
enabled = true
EOF
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

![Fail2Ban](img/fail2ban-sshd.png)

Логи Suricata: /var/log/suricata/fast.log и eve.json.
Fail2Ban смотрит /var/log/auth.log.

## Задание 1

С check гонял nmap на 192.168.114.130 по методичке: -sA, -sT, -sS, -sV.

![nmap задание 1](img/task1-nmap.png)

По скрину: host up. -sA: порты unfiltered. -sT/-sS/-sV: среди top-1000 портов все closed.

```text
(сюда потом кусок Suricata fast.log / Fail2Ban status после сканов)
```

Комментарий: проверки с check сделал. Fail2Ban на сканы портов обычно не банит (jail sshd смотрит логин по SSH). Осталось снять с target хвост Suricata и status Fail2Ban.

## Задание 2

Тоже с check по методичке.

```text

```

Комментарий:
