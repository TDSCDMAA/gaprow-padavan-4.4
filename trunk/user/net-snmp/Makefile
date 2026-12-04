#
# net-snmp for Padavan (uClibc / mipsel)
#
# Purpose: build a small, read-only snmpd that exposes the standard MIB-II
#     groups a router is expected to answer:
#       1.3.6.1.2.1.1    system       (sysDescr, sysName, sysUpTime)
#       1.3.6.1.2.1.2    interfaces   (ifTable: counters, speed, status)
#       1.3.6.1.2.1.4.20 ipAddrTable
#       1.3.6.1.2.1.4.22 ipNetToMediaTable  <-- the ARP table
#
#     ipNetToMediaTable (1.3.6.1.2.1.4.22) is the one that matters for
#     layer-3 topology discovery: an upstream controller (e.g. iKuai Q3000
#     "SNMP L3 discovery") walks it to learn the REAL MAC of every host
#     sitting behind this router, instead of only seeing the router's own
#     MAC on every packet.
#
# Layout follows trunk/user/minidlna and trunk/libs/libssl:
#     download_test -> extract_test -> config_test -> build -> romfs
#

SRC_NAME = net-snmp-5.9.4
SRC_URL  = https://sourceforge.net/projects/net-snmp/files/net-snmp/5.9.4/$(SRC_NAME).tar.gz/download

THISDIR  = $(shell pwd)

#
# ==== libpcre ====
# net-snmp includes <pcre.h> when HAVE_PCRE_H is defined. Padavan's libpcre
# is shipped as a zip and only extracted during the libs pass, so at the
# time user/net-snmp configures, $(STAGEDIR)/include/pcre.h may be missing.
# We therefore force HAVE_PCRE_H off (net-snmp falls back to POSIX regex,
# which is fine for a read-only agent) AND add the extracted libpcre source
# dir to the include path as a belt-and-braces fallback.
PCRE_VER    = 8.43
PCRE_SRCDIR = $(ROOTDIR)/libs/libpcre/pcre-$(PCRE_VER)

#
# ==== cross compile options ====
# 1) net-snmp's configure probes a lot of host capabilities. Without an
#    explicit --host/--build it happily produces an x86 binary, which then
#    fails to link/copy into the mipsel rootfs. Always pass both.
# 2) uClibc quirks:
#    - embedded perl / perl modules / python are host-only tooling -> off
#    - kmem usage is Linux-specific and broken on uClibc -> off
#    - several checks cannot be run when cross compiling -> preset ac_cv_*
# 3) Size control: keep snmpd only. No manuals, no trapd, no shared libs.
# 4) MIB module selection: we rely on net-snmp's DEFAULT module set, which
#    already contains the whole MIB-II group - system_mib, interfaces, ip
#    (ipAddrTable), at (ipNetToMediaTable = the ARP table), icmp, tcp, udp.
#    Passing --with-mib-modules="mibII/at ..." is unnecessary here and risks
#    either a duplicate module (build/link error) or a misspelt module name
#    (configure error), so we only EXCLUDE the heavy "host" (hrSystem)
#    module, which is the one that drags in extra dependencies.
#
NS_CFLAGS  = -Os -ffunction-sections -fdata-sections -D_GNU_SOURCE -D_FILE_OFFSET_BITS=64
NS_CFLAGS += -I$(STAGEDIR)/include
NS_CFLAGS += -I$(PCRE_SRCDIR)

NS_LDFLAGS  = -Wl,--gc-sections
NS_LDFLAGS += -L$(STAGEDIR)/lib

# Pre-answered configure cache entries for checks that cannot be probed
# while cross compiling, plus the forced PCRE decision described above.
NS_CACHE = \
	ac_cv_header_pcre_h=no \
	ac_cv_header_regex_h=yes \
	ac_cv_header_sys_socket_h=yes \
	ac_cv_header_sys_sockio_h=yes \
	ac_cv_header_sys_ioctl_h=yes \
	ac_cv_header_sys_param_h=yes \
	ac_cv_header_syslog_h=yes \
	ac_cv_header_netinet_in_h=yes \
	ac_cv_header_netinet_tcp_h=yes \
	ac_cv_header_linux_ethtool_h=yes \
	ac_cv_ETC_MNTTAB=/etc/mtab \
	ac_cv_etype=int \
	ac_cv_have_struct_sockaddr_storage=yes \
	ac_cv_have_ss_family=yes \
	ac_cv_func_getaddrinfo=yes \
	ac_cv_func_gethostbyname=yes \
	ac_cv_func_getifaddrs=yes \
	ac_cv_func_if_nameindex=yes \
	ac_cv_func_gethostname=yes \
	ac_cv_func_sigaction=yes \
	ac_cv_func_sigblock=no \
	ac_cv_func_sigsetmask=no

all: download_test extract_test config_test
	$(MAKE) -j$(HOST_NCPU) -C $(SRC_NAME)

download_test:
	( if [ ! -f $(SRC_NAME).tar.gz ]; then \
		wget -t5 --timeout=30 --no-check-certificate -O $(SRC_NAME).tar.gz $(SRC_URL); \
	fi )

extract_test:
	( if [ ! -d $(SRC_NAME) ]; then \
		tar -xzf $(SRC_NAME).tar.gz; \
	fi )

config_test:
	( if [ -f ./config_done ]; then \
		echo "the same configuration"; \
	else \
		make configure && touch config_done; \
	fi )

configure:
	( cd $(SRC_NAME) ; \
	$(NS_CACHE) \
	CFLAGS="$(NS_CFLAGS)" LDFLAGS="$(NS_LDFLAGS)" \
	./configure \
		--prefix=/usr \
		--host=$(HOST_TARGET) \
		--build=$(HOST_BUILD) \
		--with-defaults \
		--disable-embedded-perl \
		--without-perl-modules \
		--without-python \
		--disable-manuals \
		--disable-ucd-snmp-compatibility \
		--disable-shared \
		--enable-static \
		--with-out-mib-modules="host" \
		--without-openssl \
		--without-libwrap \
		--without-kmem-usage \
		--without-dmalloc \
		--without-efence \
		--without-rsaref \
		--with-logfile=/var/log/snmpd.log \
		--with-persistent-directory=/etc/storage/snmp \
		; \
	)

clean:
	if [ -f $(SRC_NAME)/Makefile ] ; then \
		$(MAKE) -C $(SRC_NAME) distclean ; \
	fi ; \
	rm -f config_done

romfs:
	$(ROMFSINST) -p +x $(THISDIR)/$(SRC_NAME)/agent/snmpd /usr/sbin/snmpd
	$(ROMFSINST) -p +x $(THISDIR)/snmpd.sh /usr/bin/snmpd.sh
