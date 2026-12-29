JDK_HOME ?= /usr/local/j2sdk

ifdef TARGET
        CROSS_PREFIX:=$(TARGET)-
else
        CROSS_PREFIX:=
endif
CC:=$(CROSS_PREFIX)gcc
LD:=$(CROSS_PREFIX)ld
AR:=$(CROSS_PREFIX)ar
RANLIB:=$(CROSS_PREFIX)ranlib
STRIP:=$(CROSS_PREFIX)strip
CFLAGS = -g -c -fPIC -std=gnu89 -I$(JDK_HOME)/include/ -I$(JDK_HOME)/include/linux -DO_BINARY=0 -Dstricmp=strcasecmp -I../../../native/include

OBJFILES=sage_media_image_ImageLoader.o imageload.o
# Older libjpeg builds put the archive at the root; libtool builds use .libs.
JPEG_LIB=$(if $(wildcard ../../codecs/jpeg-6b/libjpeg.a),../../codecs/jpeg-6b/libjpeg.a,../../codecs/jpeg-6b/.libs/libjpeg.a)

libImageLoader.so: $(OBJFILES) imageloader.exports
	$(CC) -shared -o libImageLoader.so $(OBJFILES) ../../codecs/giflib/lib/.libs/libgif.a ../../codecs/libpng/.libs/libpng12.a $(JPEG_LIB) -lz ../../codecs/tiff/libtiff/.libs/libtiff.a -L../../swscale -lswscale -Wl,--version-script=imageloader.exports

imagetest: $(OBJFILES)
	$(CC) -DO_BINARY=0 -g -o imagetest test.c $(OBJFILES) ../../codecs/giflib/lib/.libs/libgif.a ../../codecs/libpng/.libs/libpng12.a $(JPEG_LIB) -lz ../../codecs/tiff/libtiff/.libs/libtiff.a -lm -L../../swscale -lswscale

clean:
	rm -f *.o libImageLoader.so *.c~ *.h~ *.class
