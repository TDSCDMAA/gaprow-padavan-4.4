# Padavan4.4固件编译

如需自己编译则点击Fork到您的仓库，然后点击Actions进入编译模式，我用的是小米R4A，那么你自己改成你的型号即可
如：原本文件是MI-R4A的，列如你是MI-4的设备，那就将MI-R4A编辑文件里面的所有写着MI-R4A的名称改成MI-4即可是小米4千兆版的编译

# 支持的型号：
 - CR660x
 - JCG-Q20
 - JCG-AC860M
 - JCG-836PRO
 - JCG-Y2
 - DIR-878
 - DIR-882
 - K2P
 - K2P-USB
 - NETGEAR-BZV
 - MR2600
 - MI-4
 - MI-R4A
 - MI-R3G
 - MI-R3P
 - R2100
 - XY-C1

其余型号不知，请自行测试编译，我只测试了MI-R4A的编译，一切正常。



---

# SNMP 支持（feat/snmp-support）

本分支为固件加入 net-snmp 5.9.4 的只读 `snmpd`，用于上游设备做 **SNMP 三层拓扑发现**。

## 为什么需要它

上游控制器（如 iKuai Q3000 的「SNMP 三层发现」、LibreNMS、Zabbix、PRTG）通过
`ipNetToMediaTable`（`.1.3.6.1.2.1.4.22`）读取路由器的 ARP 表，从而拿到**路由器后面
每台设备的真实 MAC**。没有 snmpd 时，上游只能看到路由器自己的 MAC，所有下游设备会被
识别成同一台。

## 暴露的 OID

| OID | 内容 |
|---|---|
| `1.3.6.1.2.1.1` | system（sysDescr / sysName / sysUpTime） |
| `1.3.6.1.2.1.2.2` | interfaces（ifDescr / ifPhysAddress / 流量计数） |
| `1.3.6.1.2.1.4.20` | ipAddrTable |
| `1.3.6.1.2.1.4.22` | **ipNetToMediaTable（ARP 表）** |

## 启用方式

所有 27 个机型模板已默认打开：

```
CONFIG_FIRMWARE_INCLUDE_NET_SNMP=y
```

刷好固件后 snmpd 会随开机自启动。运行时用 nvram 配置：

```sh
nvram set snmpd_enable=1              # 0 = 不自启
nvram set snmpd_rocommunity=public    # 只读团体字
nvram set snmpd_syslocation=Home
nvram set snmpd_syscontact=admin@localhost
nvram set snmpd_port=161
nvram set snmpd_bindif=br0            # 留空 = 监听所有接口
nvram commit
/usr/bin/snmpd.sh restart
```

## 已知坑：agentaddress 必须写完整形式

`agentaddress udp:161` 在 MI-R4A 上会报：

```
Error opening specified endpoint "udp:161"
Server Exiting with code 1
```

改成 `udp:0.0.0.0:161` 就正常。本仓库的启动脚本已经用完整形式生成配置，无需手动处理。
如果手工调试，务必也写完整形式。

## 自检

```sh
/usr/bin/snmpd.sh status
netstat -lnup | grep 161
snmpwalk -v2c -c public 127.0.0.1 1.3.6.1.2.1.4.22   # ARP 表，应有输出
snmpwalk -v2c -c public 127.0.0.1 1.3.6.1.2.1.2.2.1.2 # 接口名列表
```

## 改动清单

| 文件 | 作用 |
|---|---|
| `trunk/user/net-snmp/Makefile` | 交叉编译 net-snmp，产出 `snmpd` |
| `trunk/user/net-snmp/snmpd.sh` | 启动脚本，nvram 配置 + 自动生成配置 |
| `trunk/user/Makefile` | `CONFIG_FIRMWARE_INCLUDE_NET_SNMP` 挂载该包 |
| `trunk/user/scripts/autostart.sh` | 开机自启 |
| `trunk/configs/templates/*.config` | 27 个机型默认开启 |
| `.github/workflows/snmp-build-test.yml` | CI：本机实测 ARP 表 + 交叉编译校验 |

## CI 验证

`.github/workflows/snmp-build-test.yml` 做两件事：

1. `snmp-native-test`：在 x86 上按**完全相同的 configure 参数**编译 net-snmp，
   起 snmpd，加一条假 ARP 记录，walk `.1.3.6.1.2.1.4.22`，断言能读到 MAC。
   —— 交叉编译只能证明「编得过」，这个任务才能证明「ARP 表真的出得来」。
2. `build-firmware`：真正交叉编译 MI-R4A 固件，并断言
   `romfs/usr/sbin/snmpd` 与 `romfs/usr/bin/snmpd.sh` 都已进包。
