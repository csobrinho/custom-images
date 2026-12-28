FROM gcc:16 AS build
COPY nvenc_fix.c /src/
# No libc deps, so it preloads into both glibc and musl (e.g. Plex) binaries. Without _GNU_SOURCE,
# since glibc >= 2.38 would redirect sscanf to __isoc23_sscanf, which musl lacks; RTLD_NEXT then
# comes from here (same value in glibc and musl). The checks fail the build if a gcc/glibc bump
# breaks that, instead of shipping a .so that kills musl apps.
RUN sed -i 's/^#define _GNU_SOURCE$//' /src/nvenc_fix.c \
 && gcc -shared -fPIC -O2 -std=gnu17 -nostdlib -fno-stack-protector -U_FORTIFY_SOURCE \
      -D'RTLD_NEXT=((void *)-1l)' -o /libnvenc_fix.so /src/nvenc_fix.c \
 && if readelf -d /libnvenc_fix.so | grep NEEDED; then \
      echo "nvenc-fix: unexpected library dependency" >&2; exit 1; \
    fi \
 && bad=$(nm -D --undefined-only /libnvenc_fix.so | \
      awk '$2 ~ /^__/ && $2 != "__isoc99_sscanf" {print $2}') \
 && if [ -n "$bad" ]; then echo "nvenc-fix: glibc-only symbols: $bad" >&2; exit 1; fi

FROM scratch
COPY --from=build /libnvenc_fix.so /
