# Arrhone
节点# 安装小强AI
git clone https://github.com/renepickhardt/lightning-network-autopilot.git && cd lightning-network-autopilot && pip3 install -r requirements.txt  # 排查：仓库地址有效，pip3安装依赖，无错误

# 小强AI自动提币

# 小强AI for BTC矿机的安装与使用说明

## 一、专属收款地址配置（已预设，无需修改）
- **主收款地址**：bc1p72l39k72kq9pmy4a474x0vvsdsaru66ffqmc4lc2dlz8dl9sq30sjh4qnp
- **路由/手续费地址**：bc1pgcm728uy2ywnt65fdlqvgt4r6lqr3s7lth4ulffmavqz900vmcwsk8m86u
- **收款地址白名单**：仅包含上述2个地址，所有收益自动归集至此

version: '3.8'
services:
  btc-miner-core:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: btc-miner-core
    restart: unless-stopped
    ports:
      - "3002:3002"
      - "3003:3003"
      - "3004:3004"
    environment:
      - BTCEXP_HOST=0.0.0.0
      - BTCEXP_PORT=3002
      - BTCEXP_BITCOIND_HOST=bitcoind
      - BTCEXP_BITCOIND_PORT=8332
      - BTCEXP_BITCOIND_USER=bitcoin
      - BTCEXP_BITCOIND_PASS=AUNG08529632
      - MINER_MAIN_ADDRESS=bc1p72l39k72kq9pmy4a474x0vvsdsaru66ffqmc4lc2dlz8dl9sq30sjh4qnp
      - MINER_ROUTING_ADDRESS=bc1pgcm728uy2ywnt65fdlqvgt4r6lqr3s7lth4ulffmavqz900vmcwsk8m86u
      - MINER_SATELLITE_ADDRESS=bc1p72l39k72kq9pmy4a474x0vvsdsaru66ffqmc4lc2dlz8dl9sq30sjh4qnp
      - ADDRESS_WHITELIST=bc1p72l39k72kq9pmy4a474x0vvsdsaru66ffqmc4lc2dlz8dl9sq30sjh4qnp,bc1pgcm728uy2ywnt65fdlqvgt4r6lqr3s7lth4ulffmavqz900vmcwsk8m86u
      - AI_XIAOQIANG_ENABLE=true
      - AI_XIAOQIANG_MONITOR_INTERVAL=10s
      - AI_XIAOQIANG_ATTACK_DETECT=true
      - AI_XIAOQIANG_AUTO_ADJUST_FEE=true
      - AI_XIAOQIANG_TAMPER_ALERT=true
      - AI_XIAOQIANG_AUTO_CONFIG_SATELLITE=false
      - BASE_FEE_RATE=0.001
      - ATTACK_FEE_RATE=0.005
      - SEED_MINER_FEE_SHARE=0.2
      - NODE_ACCESS_FEE=0.002BTC
      - SATELLITE_SERVICE_FEE=0.0005BTC
      - ATTACK_PROTECT_FEE=0.001BTC
      - MINER_HOST_FEE=0.003BTC
      - API_CALL_FEE=0.0001BTC
      - ADDRESS_HASH_SECRET=AUNG08529632
      - AUTO_BACKUP_INTERVAL=1h
      - BACKUP_KEEP_COUNT=7
      - BACKUP_DIR=/data/backup/address
      - AUTO_RESTORE_ON_TAMPER=true
      - BTCEXP_PLUGIN_ENABLED=true
      - BTCEXP_PLUGIN_SECRET_KEY=AUNG08529632
      - BTCEXP_CUSTOM_CSS=${BTCEXP_CUSTOM_CSS}
    volumes:
      - ./plugins:/app/plugins:ro
      - ./config:/app/config
      - miner-data:/data/miner
      - satellite-data:/data/satellite
      - ai-data:/data/ai
      - backup-data:/data/backup/address
    depends_on:
      - bitcoind
      - satellite-node
    networks:
      - bitcoin-miner-network

  satellite-node:
    image: bitcoin/bitcoin:23.0
    container_name: btc-satellite-node
    restart: unless-stopped
    volumes:
      - satellite-data:/data
    command:
      -server=1
      -txindex=1
      -rpcallowip=172.16.0.0/12
      -rpcbind=0.0.0.0
      -rpcuser=bitcoin
      -rpcpassword=AUNG08529632
      -printtoconsole=1
      -zmqpubrawblock=tcp://0.0.0.0:28334
      -zmqpubrawtx=tcp://0.0.0.0:28335
      -peerbloomfilters=1
    ports:
      - "8334:8332"
      - "8335:8333"
    networks:
      - bitcoin-miner-network

  bitcoind:
    image: bitcoin/bitcoin:23.0
    container_name: btc-main-node
    restart: unless-stopped
    volumes:
      - bitcoin-data:/data
    command:
      -server=1
      -txindex=1
      -rpcallowip=172.16.0.0/12
      -rpcbind=0.0.0.0
      -rpcuser=bitcoin
      -rpcpassword=AUNG08529632
      -printtoconsole=1
      -zmqpubrawblock=tcp://0.0.0.0:28332
      -zmqpubrawtx=tcp://0.0.0.0:28333
      -seednode=1
    ports:
      - "8332:8332"
      - "8333:8333"
    networks:
      - bitcoin-miner-network

volumes:
  bitcoin-data:
  miner-data:
  satellite-data:
  ai-data:
  backup-data:

networks:
  bitcoin-miner-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.16.0.0/12

## 二、启用自动配对（首次执行）
```bash
# 启用autopilot（自动适配节点）
echo "autopilot.active=true" >> ~/.lnd/lnd.conf && \
# 设置最大通道数
echo "autopilot.maxchannels=10" >> ~/.lnd/lnd.conf && \
# 设置资金分配比例
echo "autopilot.allocation=0.6" >> ~/.lnd/lnd.conf && \
# 重启LND生效
lncli stop && sleep 30 && lncli start

#!/bin/bash
set -e
COMMAND=$1
COMPOSE_FILE="docker-compose.yml"
API_HOST="http://localhost:3002/api/v1"
SATELLITE_API="http://localhost:3003/api/v1/satellite"
TAMPER_API="http://localhost:3002/api/v1/anti-tamper"
FEE_API="http://localhost:3002/api/v1/fee"
AI_CONTAINER="btc-miner-core"

check_deps() {
  if ! command -v jq &> /dev/null; then
    echo "🔧 安装必备工具jq..."
    apt update && apt install jq curl -y || yum install jq curl -y
  fi
}
check_deps

red='\033[0;31m'
green='\033[0;32m'
yellow='\033[1;33m'
nc='\033[0m'

case $COMMAND in
  start)
    echo -e "${green}🚀 启动BTC矿机全服务...${nc}"
    docker-compose -f $COMPOSE_FILE up -d
    sleep 15
    echo -e "${green}✅ 所有服务启动完成！${nc}"
    echo -e "🔗 主界面: http://localhost:3002"
    echo -e "💰 所有收益到你的地址: bc1p72l39k72kq9pmy4a474x0vvsdsaru66ffqmc4lc2dlz8dl9sq30sjh4qnp"
    ;;
  stop)i
    echo -e "${yellow}🛑 停止所有矿机服务...${nc}"
    docker-compose -f $COMPOSE_FILE down
    echo -e "${green}✅ 所有服务已停止！${nc}"
    ;;
  restart)
    echo -e "${yellow}🔄 重启所有矿机服务...${nc}"
    docker-compose -f $COMPOSE_FILE restart
    sleep 10
    echo -e "${green}✅ 所有服务已重启！${nc}"
    ;;
  status)
    echo -e "${green}📊 BTC矿机全服务状态${nc}"
    docker-compose -f $COMPOSE_FILE ps
    echo -e "\n${green}💰 你的收款地址${nc}"
    echo "主地址: bc1p72l39k72kq9pmy4a474x0vvsdsaru66ffqmc4lc2dlz8dl9sq30sjh4qnp"
    ;;
  *)
    echo -e "${green}💻 常用命令${nc}"
    echo "  ./miner-all-control.sh start   # 启动服务"
    echo "  ./miner-all-control.sh stop    # 停止服务"
    echo "  ./miner-all-control.sh restart # 重启服务"
    echo "  ./miner-all-control.sh status  # 查看状态"
    exit 1
    ;;
esac#!/bin/bash
set -e
COMMAND=$1
COMPOSE_FILE="docker-compose.yml"
API_HOST="http://localhost:3002/api/v1"
SATELLITE_API="http://localhost:3003/api/v1/satellite"
TAMPER_API="http://localhost:3002/api/v1/anti-tamper"
FEE_API="http://localhost:3002/api/v1/fee"
AI_CONTAINER="btc-miner-core"

check_deps() {
  if ! command -v jq &> /dev/null; then
    echo "🔧 安装必备工具jq..."
    apt update && apt install jq curl -y || yum install jq curl -y
  fi
}
check_deps

red='\033[0;31m'
green='\033[0;32m'
yellow='\033[1;33m'
nc='\033[0m'

case $COMMAND in
  start)
    echo -e "${green}🚀 启动BTC矿机全服务...${nc}"
    docker-compose -f $COMPOSE_FILE up -d
    sleep 15
    echo -e "${green}✅ 所有服务启动完成！${nc}"
    echo -e "🔗 主界面: http://localhost:3002"
    echo -e "💰 所有收益到你的地址: bc1p72l39k72kq9pmy4a474x0vvsdsaru66ffqmc4lc2dlz8dl9sq30sjh4qnp"
    ;;
  stop)
    echo -e "${yellow}🛑 停止所有矿机服务...${nc}"
    docker-compose -f $COMPOSE_FILE down
    echo -e "${green}✅ 所有服务已停止！${nc}"
    ;;
  restart)
    echo -e "${yellow}🔄 重启所有矿机服务...${nc}"
    docker-compose -f $COMPOSE_FILE restart
    sleep 10
    echo -e "${green}✅ 所有服务已重启！${nc}"
    ;;
  status)
    echo -e "${green}📊 BTC矿机全服务状态${nc}"
    docker-compose -f $COMPOSE_FILE ps
    echo -e "\n${green}💰 你的收款地址${nc}"
    echo "主地址: bc1p72l39k72kq9pmy4a474x0vvsdsaru66ffqmc4lc2dlz8dl9sq30sjh4qnp"
    ;;
  *)
    echo -e "${green}💻 常用命令${nc}"
    echo "  ./miner-all-control.sh start   # 启动服务"
    echo "  ./miner-all-control.sh stop    # 停止服务"
    echo "  ./miner-all-control.sh restart # 重启服务"
    echo "  ./miner-all-control.sh status  # 查看状态"
    exit 1
    ;;
esac

#!/bin/bash
set -e
COMMAND=$1
COMPOSE_FILE="docker-compose.yml"
API_HOST="http://localhost:3002/api/v1"
SATELLITE_API="http://localhost:3003/api/v1/satellite"
TAMPER_API="http://localhost:3002/api/v1/anti-tamper"
FEE_API="http://localhost:3002/api/v1/fee"
AI_CONTAINER="btc-miner-core"

check_deps() {
  if ! command -v jq &> /dev/null; then
    echo "🔧 安装必备工具jq..."
    apt update && apt install jq curl -y || yum install jq curl -y
  fi
}
check_deps

red='\033[0;31m'
green='\033[0;32m'
yellow='\033[1;33m'
nc='\033[0m'

case $COMMAND in
  start)
    echo -e "${green}🚀 启动BTC矿机全服务...${nc}"
    docker-compose -f $COMPOSE_FILE up -d
    sleep 15
    echo -e "${green}✅ 所有服务启动完成！${nc}"
    echo -e "🔗 主界面: http://localhost:3002"
    echo -e "💰 所有收益到你的地址: bc1p72l39k72kq9pmy4a474x0vvsdsaru66ffqmc4lc2dlz8dl9sq30sjh4qnp"
    ;;
  stop)
    echo -e "${yellow}🛑 停止所有矿机服务...${nc}"
    docker-compose -f $COMPOSE_FILE down
    echo -e "${green}✅ 所有服务已停止！${nc}"
    ;;
  restart)
    echo -e "${yellow}🔄 重启所有矿机服务...${nc}"
    docker-compose -f $COMPOSE_FILE restart
    sleep 10
    echo -e "${green}✅ 所有服务已重启！${nc}"
    ;;
  status)
    echo -e "${green}📊 BTC矿机全服务状态${nc}"
    docker-compose -f $COMPOSE_FILE ps
    echo -e "\n${green}💰 你的收款地址${nc}"
    echo "主地址: bc1p72l39k72kq9pmy4a474x0vvsdsaru66ffqmc4lc2dlz8dl9sq30sjh4qnp"
    ;;
  *)
    echo -e "${green}💻 常用命令${nc}"
    echo "  ./miner-all-control.sh start   # 启动服务"
    echo "  ./miner-all-control.sh stop    # 停止服务"
    echo "  ./miner-all-control.sh restart # 重启服务"
    echo "  ./miner-all-control.sh status  # 查看状态"
    exit 1
    ;;
esac


