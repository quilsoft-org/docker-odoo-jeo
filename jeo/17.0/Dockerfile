# ============================================================
# STAGE 1: builder — compila todo, después lo descartamos
# ============================================================
FROM ubuntu:jammy AS builder

SHELL ["/bin/bash", "-xo", "pipefail", "-c"]

ENV LANG=en_US.UTF-8
ENV ODOO_VERSION=17.0
ARG ODOO_RELEASE
ENV ODOO_RELEASE=${ODOO_RELEASE}
ENV ODOO_HOME=/odoo
ENV VENV_PATH=/odoo/venv

# Mirror apt (ARG para construir en otros lados sin editar el Dockerfile)
ARG APT_MIRROR=http://ubuntu.unc.edu.ar

RUN sed -i "s|http://archive.ubuntu.com|${APT_MIRROR}|g" /etc/apt/sources.list && \
    apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        git \
        npm \
        python3-dev \
        python3-pip \
        python3-venv \
        build-essential \
        gcc \
        libpq-dev \
        libldap2-dev \
        libsasl2-dev \
        libssl-dev && \
    rm -rf /var/lib/apt/lists/*

# Crear venv (Python 3.10 nativo de jammy)
RUN python3 -m venv ${VENV_PATH}
ENV PATH="${VENV_PATH}/bin:${PATH}"

# Actualizar pip
RUN pip install --no-cache-dir --upgrade pip setuptools wheel

# Descargar Odoo: seguimos la rama ${ODOO_VERSION} (HEAD móvil) para traer siempre
# los últimos cambios. En lugar de `git clone` (que no se puede reanudar y falla
# cuando github.com:443 se corta por la VPN/red intermitente), descargamos el
# tarball con curl usando reintentos + reanudación parcial (-C -), mucho más
# robusto ante cortes. El tarball de HEAD de rama equivale exactamente al
# `git clone --depth 1 --branch`, y ya no hace falta borrar .git (no lo trae).
RUN set -e; \
    url="https://github.com/odoo/odoo/archive/refs/heads/${ODOO_VERSION}.tar.gz"; \
    cd /tmp && \
    curl -fSL --retry 30 --retry-delay 3 --retry-all-errors -C - -o odoo.tar.gz "$url" && \
    mkdir -p ${ODOO_HOME}/odoo-src && \
    tar -xzf odoo.tar.gz --strip-components=1 -C ${ODOO_HOME}/odoo-src && \
    rm -f odoo.tar.gz

# Odoo 17 pinnea gevent==21.8.0 y greenlet==1.1.2 para Python 3.10 (jammy), pero
# gevent 21.8.0 no tiene wheel Linux cp310 y no compila con Cython 3.x. Subimos a
# las versiones que Odoo ya usa para 3.11+ (gevent 22.10.2 + greenlet 2.0.2),
# que sí traen wheel cp310.
#
# Para Python < 3.12 (jammy = 3.10) Odoo pineea pyopenssl==21.0.0 + cryptography==3.4.8,
# pero necesitamos pyOpenSSL >= 24.1.0 (firma digital AFIP / pyafipws). Subimos a las
# mismas versiones que Odoo ya valida para 3.12: pyopenssl 24.1.0 + cryptography 42.0.8
# (pyOpenSSL 24.1.0 requiere cryptography >= 41.0.5, no puede quedar en 3.4.8).
#
# Para Python 3.10 Odoo pinnea lxml==4.8.0, que trae libxml2 2.9.12 embebida.
# Necesitamos libxml2 >= 2.10.0, así que subimos a lxml 5.2.1 (la que Odoo ya
# valida para 3.12, trae libxml2 2.12.6 y tiene wheel cp310). Desde lxml 5.2
# lxml.html.clean es un paquete aparte: quitamos el marker de lxml-html-clean
# para que también se instale en 3.10.
RUN sed -i \
    's/gevent==21.8.0/gevent==22.10.2/; s/greenlet==1.1.2/greenlet==2.0.2/; \
     s/pyopenssl==21.0.0/pyopenssl==24.1.0/; \
     s/cryptography==3.4.8/cryptography==42.0.8/; \
     s/^lxml==4.8.0 ; python_version <= .3.10./lxml==5.2.1/; \
     s/^lxml-html-clean; python_version >= .3.12./lxml-html-clean/' \
    ${ODOO_HOME}/odoo-src/requirements.txt

# Instalar requerimientos de Odoo Core
RUN pip install --no-cache-dir -r ${ODOO_HOME}/odoo-src/requirements.txt

# Instalar dependencias extra comunes en módulos Odoo
RUN pip install --no-cache-dir \
    python-magic \
    num2words \
    odfpy \
    pdfminer.six \
    phonenumbers \
    python-ldap \
    qrcode \
    Pillow \
    reportlab \
    vobject \
    watchdog \
    xlrd \
    xlwt

# Requerimientos adicionales del usuario.
# Varios son git+https://github.com/... que pip clona sin reintento; como
# github.com:443 se corta intermitentemente (VPN), reintentamos el bloque entero.
# pip es idempotente: cada reintento solo reclona lo que falló.
COPY ./requirements /req
RUN set -e; \
    ok=0; \
    for i in $(seq 1 5); do \
        if pip install --no-cache-dir -r /req/requirements.txt && \
           pip install --no-cache-dir -r /req/odoo-argentina.txt && \
           pip install --no-cache-dir -r /req/adhoc-aeroo_reports.txt; then \
            ok=1; \
            break; \
        fi; \
        echo "pip install de requirements falló (intento $i/5), reintentando en 5s..."; \
        sleep 5; \
    done; \
    [ "$ok" = 1 ] || { echo "pip install agotó los 5 reintentos"; exit 1; }; \
    rm -rf /req

# Instalar rtlcss y limpiar cache de npm
RUN npm install -g rtlcss && npm cache clean --force

# ============================================================
# STAGE 2: runtime — ubuntu:jammy para Python 3.10 (Odoo 17 no soporta 3.12)
# ============================================================
FROM ubuntu:jammy AS runtime

LABEL maintainer="Jorge Obiols <jorge.obiols@gmail.com>"
SHELL ["/bin/bash", "-xo", "pipefail", "-c"]

ENV LANG=en_US.UTF-8
ENV ODOO_VERSION=17.0
ARG ODOO_RELEASE
ENV ODOO_RELEASE=${ODOO_RELEASE}
ENV ODOO_HOME=/odoo
ENV VENV_PATH=/odoo/venv
ENV PATH="${VENV_PATH}/bin:${ODOO_HOME}/odoo-src:${PATH}"

# Mirror apt (ARG para construir en otros lados sin editar el Dockerfile)
ARG APT_MIRROR=http://ubuntu.unc.edu.ar

# Solo librerías de RUNTIME (sin *-dev, sin build-essential, sin git, sin npm)
RUN sed -i "s|http://archive.ubuntu.com|${APT_MIRROR}|g" /etc/apt/sources.list && \
    apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        git \
        gnupg \
        fonts-dejavu-core \
        fonts-noto-cjk \
        libssl3 \
        libpq5 \
        libldap-2.5-0 \
        libmagic1 \
        libsasl2-2 \
        node-less \
        python3 \
        xz-utils && \
    # Instalar wkhtmltopdf
    TARGETARCH=${TARGETARCH:-$(dpkg --print-architecture)} && \
    case ${TARGETARCH} in \
        "amd64") WKHTMLTOPDF_SHA=967390a759707337b46d1c02452e2bb6b2dc6d59 ;; \
        "arm64") WKHTMLTOPDF_SHA=90f6e69896d51ef77339d3f3a20f8582bdf496cc ;; \
    esac && \
    curl --retry 5 --retry-delay 3 --retry-all-errors -o wkhtmltox.deb -sSL \
        https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${TARGETARCH}.deb && \
    echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c - && \
    apt-get install -y --no-install-recommends ./wkhtmltox.deb && \
    rm -rf /var/lib/apt/lists/* wkhtmltox.deb


# Instalar dependencias de librerías gráficas para reportes
RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    libcairo2 \
    libpango-1.0-0 \
    libpangocairo-1.0-0 \
    libgdk-pixbuf2.0-0 \
    libffi8 \
    shared-mime-info && \
    rm -rf /var/lib/apt/lists/*

# Instalar cliente PostgreSQL desde el repo oficial
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ jammy-pgdg main' > /etc/apt/sources.list.d/pgdg.list && \
    curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc | gpg --dearmor -o /etc/apt/trusted.gpg.d/postgresql.gpg && \
    apt-get update && \
    apt-get install --no-install-recommends -y postgresql-client && \
    rm -rf /var/lib/apt/lists/*

# Crear usuario odoo
RUN addgroup --gid 1100 odoo && \
    adduser --system --uid 1100 --gid 1100 \
            --shell /bin/bash --home ${ODOO_HOME} --gecos "ODOO" odoo

# Copiar artefactos compilados desde el builder
COPY --from=builder --chown=odoo:odoo ${VENV_PATH}            ${VENV_PATH}
COPY --from=builder --chown=odoo:odoo ${ODOO_HOME}/odoo-src   ${ODOO_HOME}/odoo-src
COPY --from=builder /usr/local/lib/node_modules   /usr/local/lib/node_modules
COPY --from=builder /usr/local/bin/rtlcss         /usr/local/bin/rtlcss

# Configurar directorios y permisos
ENV ETC_DIR=/opt/odoo/etc
ENV DATA_DIR=/opt/odoo/data
ENV LOG_DIR=/var/log/odoo
ENV BKP_DIR=/var/odoo/backups
ENV ADDONS_DIR=/opt/odoo/custom-addons
ENV ODOO_RC=${ETC_DIR}/odoo.conf

RUN mkdir -p ${ETC_DIR} ${DATA_DIR} ${ADDONS_DIR} ${BKP_DIR} ${LOG_DIR} /var/odoo && \
    chown -R odoo:odoo ${DATA_DIR} ${ADDONS_DIR} ${BKP_DIR} ${LOG_DIR} /var/odoo

COPY entrypoint.sh /
COPY odoo.conf ${ETC_DIR}/
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py
RUN chmod +x /entrypoint.sh /usr/local/bin/wait-for-psql.py

EXPOSE 8069 8071 8072
USER odoo
ENTRYPOINT ["/entrypoint.sh"]
CMD ["odoo-bin"]
