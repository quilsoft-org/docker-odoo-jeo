# ============================================================
# STAGE 1: builder — compila todo, después lo descartamos
# ============================================================
FROM ubuntu:noble AS builder

SHELL ["/bin/bash", "-xo", "pipefail", "-c"]

ENV LANG=en_US.UTF-8
ENV ODOO_VERSION=15.0
ARG ODOO_RELEASE
ENV ODOO_RELEASE=${ODOO_RELEASE}
ENV ODOO_HOME=/odoo
ENV VENV_PATH=/odoo/venv

# Mirror apt (ARG para construir en otros lados sin editar el Dockerfile)
ARG APT_MIRROR=http://ubuntu.unc.edu.ar

RUN sed -i "s|http://archive.ubuntu.com|${APT_MIRROR}|g" /etc/apt/sources.list.d/ubuntu.sources && \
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
        libssl-dev \
        patch && \
    rm -rf /var/lib/apt/lists/*

# Crear venv (Python 3.12 nativo de noble)
RUN python3 -m venv ${VENV_PATH}
ENV PATH="${VENV_PATH}/bin:${PATH}"

# Actualizar pip. Odoo 15 importa pkg_resources, que setuptools eliminó en la 82:
# fijamos setuptools<82 (sin esto odoo-bin no arranca).
RUN pip install --no-cache-dir --upgrade pip "setuptools<82" wheel

# Clonar Odoo: seguimos la rama ${ODOO_VERSION} (HEAD móvil) para traer siempre
# los últimos cambios. Eliminar .git para ahorrar ~200MB.
RUN git clone --depth 1 --branch ${ODOO_VERSION} \
        https://www.github.com/odoo/odoo ${ODOO_HOME}/odoo-src && \
    rm -rf ${ODOO_HOME}/odoo-src/.git

# CVE-2026-130028 (SQL injection in read_group) has no public commit for 15.0:
# apply the official advisory patch. --fuzz=0 and the grep make the build fail
# if it stops applying (e.g. Odoo publishes the fix or changes that code),
# instead of silently shipping an unpatched image.
COPY ./patches /tmp/odoo-patches
RUN patch -d ${ODOO_HOME}/odoo-src -p1 --forward --fuzz=0 \
        < /tmp/odoo-patches/CVE-2026-130028.patch \
    && grep -q 'parse_read_group_spec(gb)' ${ODOO_HOME}/odoo-src/odoo/models.py \
    && rm -rf /tmp/odoo-patches

# Instalar requerimientos de Odoo Core (en 3.12 usa los pins Noble, frescos)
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

# Requerimientos adicionales del usuario
COPY ./requirements /req
RUN pip install --no-cache-dir -r /req/requirements.txt && \
    pip install --no-cache-dir -r /req/odoo-argentina.txt && \
    pip install --no-cache-dir -r /req/adhoc-aeroo_reports.txt && \
    rm -rf /req

# Instalar rtlcss y limpiar cache de npm
RUN npm install -g rtlcss && npm cache clean --force

# Fallar el build si algún requirement volvió a subir setuptools a >= 82
RUN python -c "import pkg_resources"

# ============================================================
# STAGE 2: runtime — ubuntu:noble (Python 3.12)
# ============================================================
FROM ubuntu:noble AS runtime

LABEL maintainer="Jorge Obiols <jorge.obiols@gmail.com>"
SHELL ["/bin/bash", "-xo", "pipefail", "-c"]

ENV LANG=en_US.UTF-8
ENV ODOO_VERSION=15.0
ARG ODOO_RELEASE
ENV ODOO_RELEASE=${ODOO_RELEASE}
ENV ODOO_HOME=/odoo
ENV VENV_PATH=/odoo/venv
ENV PATH="${VENV_PATH}/bin:${ODOO_HOME}/odoo-src:${PATH}"

# Mirror apt (ARG para construir en otros lados sin editar el Dockerfile)
ARG APT_MIRROR=http://ubuntu.unc.edu.ar

# Solo librerías de RUNTIME (sin *-dev, sin build-essential, sin git, sin npm)
RUN sed -i "s|http://archive.ubuntu.com|${APT_MIRROR}|g" /etc/apt/sources.list.d/ubuntu.sources && \
    apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        gnupg \
        fonts-dejavu-core \
        fonts-noto-cjk \
        libssl3 \
        libpq5 \
        libldap2 \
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
    curl -o wkhtmltox.deb -sSL \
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
RUN echo 'deb http://apt.postgresql.org/pub/repos/apt/ noble-pgdg main' > /etc/apt/sources.list.d/pgdg.list && \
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

# Cache para pyafipws (base sqlite que se refresca desde padron AFIP)
RUN mkdir -p ${VENV_PATH}/lib/python3.12/site-packages/pyafipws/cache && \
    chmod -R 777 ${VENV_PATH}/lib/python3.12/site-packages/pyafipws

COPY entrypoint.sh /
COPY odoo.conf ${ETC_DIR}/
COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py
RUN chmod +x /entrypoint.sh /usr/local/bin/wait-for-psql.py

EXPOSE 8069 8071 8072
USER odoo
ENTRYPOINT ["/entrypoint.sh"]
CMD ["odoo-bin"]
