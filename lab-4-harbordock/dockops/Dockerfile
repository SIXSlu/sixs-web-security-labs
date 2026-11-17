# Full image (not -slim): the seal helper is compiled in the same build.
FROM node:20
WORKDIR /opt/dockops

COPY package.json .
RUN npm install --omit=dev

COPY readflag.c /tmp/readflag.c
RUN gcc -o /usr/local/bin/readflag /tmp/readflag.c \
    && rm /tmp/readflag.c \
    && chown root:root /usr/local/bin/readflag \
    && chmod 4755 /usr/local/bin/readflag
# order matters: chown after chmod would strip the setuid bit again
# (chown clears it unconditionally in this coreutils), and a non-suid
# readflag turns the seal into a permission denied for every solver.

COPY app/ /opt/dockops/app/
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

EXPOSE 3000
ENTRYPOINT ["/entrypoint.sh"]