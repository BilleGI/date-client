AC_INIT([stevens-unp], [1.0])
AC_CONFIG_HEADERS([config.h])

AC_PROG_CC

dnl ==================================================
dnl Headers
dnl ==================================================
AC_CHECK_HEADERS([
  sys/select.h
  sys/sysctl.h
  poll.h
  sys/event.h
  strings.h
  sys/ioctl.h
  sys/filio.h
  sys/sockio.h
  pthread.h
  net/if_dl.h
  netinet/sctp.h
  
])

dnl ==================================================
dnl Functions
dnl ==================================================
AC_CHECK_FUNCS([
  bzero
  gethostbyname2
])


dnl ==================================================
dnl Check for struct sockaddr_storage
dnl ==================================================
AC_CHECK_TYPES([struct sockaddr_storage], [], [], [[
#include <sys/types.h>
#include <sys/socket.h>
]])

dnl ==================================================
dnl Check if struct sockaddr has sa_len member
dnl ==================================================
AC_CHECK_MEMBERS([struct sockaddr.sa_len], [], [], [[
#include <sys/types.h>
#include <sys/socket.h>
]])

dnl ==================================================
dnl Check for struct addrinfo
dnl ==================================================
AC_CHECK_TYPES([struct addrinfo], [], [], [[
#include <netdb.h>
]])

dnl ==================================================
dnl Check for struct if_nameindex
dnl ==================================================
AC_CHECK_TYPES([struct if_nameindex], [], [], [[
#include <net/if.h>
]])

dnl ==================================================
dnl Check for struct timespec
dnl ==================================================
AC_CHECK_TYPES([struct timespec], [], [], [[
#include <time.h>
]])

dnl ==================================================
dnl Protocol families / features
dnl ==================================================
AC_DEFINE([IPV4], [1], [IPv4 supported])
AC_DEFINE([IPV6], [1], [IPv6 supported])
AC_DEFINE([UNIXDOMAIN], [1], [UNIX domain sockets])
AC_DEFINE([MCAST], [1], [Multicast support])

AC_OUTPUT
