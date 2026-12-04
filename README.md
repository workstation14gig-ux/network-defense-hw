# Домашнее задание к занятию "Защита сети" - Дорофеев Максим

Методичка: https://github.com/netology-code/sdb-homeworks/blob/main/13-03.md

Лаба в VMware. Сеть VMnet8 192.168.114.0/24, шлюз 192.168.114.2.

- target: net-defense-target, 192.168.114.130, ens33
- check: net-defense-check, 192.168.114.20, ens33

На check apt сначала не работал: DHCP повесил ещё адрес .130 (как у target). В netplan оставил только 192.168.114.20/24, gateway и DNS 192.168.114.2. Потом ping 8.8.8.8 и apt update прошли.

## Подготовка

На target поставил Suricata. В yaml eth0 сменил на ens33.

```bash
sudo apt install -y suricata
sudo suricata-update
sudo sed -i 's/interface: eth0/interface: ens33/' /etc/suricata/suricata.yaml
sudo systemctl enable --now suricata
sudo systemctl status suricata --no-pager
```

![Suricata](img/suricata-status.png)

Fail2Ban:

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

Логи: /var/log/suricata/fast.log, /var/log/suricata/eve.json, /var/log/fail2ban.log, /var/log/auth.log.

## Задание 1

С check на 192.168.114.130 гонял nmap (-sT, -sS, -sV).

![nmap](img/task1-nmap.png)

Открыт 22/tcp ssh, OpenSSH 8.9p1. Остальные порты из top-1000 closed.

Suricata (alerts в eve.json):

![Suricata](img/task1-suricata.png)

Алерты с 192.168.114.20 на .130: LOCAL TCP SYN flood/scan to HOME_NET и LOCAL SSH port SYN.

Fail2Ban после сканов:

![Fail2Ban](img/task1-fail2ban.png)

Suricata скан поймала. Fail2Ban тут 0 failed / 0 banned: jail sshd читает auth.log (логины), а не nmap.

## Задание 2

С check по методичке: hydra к ssh на 192.168.114.130, словари users.txt / pass.txt.

![hydra](img/task2-hydra.png)

Пароль не подобрал (0 valid password). Часть воркеров оборвалась после бана.

На target Fail2Ban:

![Fail2Ban](img/task2-fail2ban.png)

Total failed: 141, currently banned: 1, Banned IP list: 192.168.114.20.

Fail2Ban отработал: после перебора с check IP .20 ушёл в бан. Hydra как раз упёрлась в это (коннекты перестали проходить).
