一键禁用ipv4

# 清空现有规则并拒绝所有 IPv4 流量
sudo iptables -F
sudo iptables -P INPUT DROP
sudo iptables -P OUTPUT DROP
sudo iptables -P FORWARD DROP



ip addr



#!/bin/bash
sudo nmcli connection modify ens3 ipv4.method disabled
sudo nmcli connection up ens3
echo "IPv4 已临时禁用（ens3）"


# 临时禁用（重启后失效）
sudo ip addr flush dev ens3
sudo ip link set dev ens3 down
# 或者用 nmcli（如果是 NetworkManager 管理）
sudo nmcli connection modify ens3 ipv4.method disabled
sudo nmcli connection up ens3



# 一键临时阻断所有IPv4流量（重启后恢复）
sudo iptables -F && sudo iptables -X && \
sudo iptables -P INPUT DROP && \
sudo iptables -P OUTPUT DROP && \
sudo iptables -P FORWARD DROP && \
echo "IPv4 已临时禁用（重启后恢复）"






# 一键临时阻断所有IPv4流量（重启后恢复）
sudo iptables -F && sudo iptables -X && \
sudo iptables -P INPUT DROP && \
sudo iptables -P OUTPUT DROP && \
sudo iptables -P FORWARD DROP && \
echo "IPv4 已临时禁用（重启后恢复）"




ip addr




# 临时禁用（重启后失效）
sudo ip addr flush dev ens3
sudo ip link set dev ens3 down
# 或者用 nmcli（如果是 NetworkManager 管理）
sudo nmcli connection modify ens3 ipv4.method disabled
sudo nmcli connection up ens3



# 清空现有规则并拒绝所有 IPv4 流量
sudo iptables -F
sudo iptables -P INPUT DROP
sudo iptables -P OUTPUT DROP
sudo iptables -P FORWARD DROP



#!/bin/bash
sudo nmcli connection modify ens3 ipv4.method disabled
sudo nmcli connection up ens3
echo "IPv4 已临时禁用（ens3）"
