#	From: @(#)Makefile	8.1 (Berkeley) 6/6/93
#	$Id$

PROG=	pac
CFLAGS+=-I${.CURDIR}/../common_source
MAN8=	pac.8
SRCS=	pac.c
.PATH:	${.CURDIR}/../common_source
LDADD=	-L${.OBJDIR}/../common_source -llpr

.include "../../Makefile.inc"
.include <bsd.prog.mk>
