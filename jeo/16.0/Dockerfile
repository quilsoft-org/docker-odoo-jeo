FROM debian:bullseye-slim AS base-image
LABEL maintainer="Odoo S.A. <info@odoo.com>"

SHELL ["/bin/bash", "-xo", "pipefail", "-c"]

# bullseye is in LTS until 2026-08-31: main stays on deb.debian.org, but its
# security pool has already moved to the Debian archive (deb.debian.org and
# security.debian.org now 404 on those .debs). Retries survive transient timeouts.
RUN printf 'deb http://deb.debian.org/debian bullseye main\ndeb http://archive.debian.org/debian-security bullseye-security main\n' \
        > /etc/apt/sources.list \
    && printf 'Acquire::Check-Valid-Until "false";\nAcquire::Retries "3";\nAcquire::http::Timeout "30";\n' \
        > /etc/apt/apt.conf.d/99no-check-valid-until

# Generate locale C.UTF-8 for postgres and general locale data
ENV LANG=C.UTF-8

# Retrieve the target architecture to install the correct wkhtmltopdf package
ARG TARGETARCH

# Install some deps, lessc and less-plugin-clean-css, and wkhtmltopdf
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        dirmngr \
        fonts-noto-cjk \
        gnupg \
        libssl-dev \
        node-less \
        npm \
        procps \
        python3-magic \
        python3-num2words \
        python3-odf \
        python3-pdfminer \
        python3-pip \
        python3-phonenumbers \
        python3-pyldap \
        python3-qrcode \
        python3-renderpm \
        python3-setuptools \
        python3-slugify \
        python3-vobject \
        python3-watchdog \
        python3-xlrd \
        python3-xlwt \
        xz-utils && \
    if [ -z "${TARGETARCH}" ]; then \
        TARGETARCH="$(dpkg --print-architecture)"; \
    fi; \
    WKHTMLTOPDF_ARCH=${TARGETARCH} && \
    case ${TARGETARCH} in \
    "amd64") WKHTMLTOPDF_ARCH=amd64 && WKHTMLTOPDF_SHA=9df8dd7b1e99782f1cfa19aca665969bbd9cc159  ;; \
    "arm64")  WKHTMLTOPDF_SHA=58c84db46b11ba0e14abb77a32324b1c257f1f22  ;; \
    "ppc64le" | "ppc64el") WKHTMLTOPDF_ARCH=ppc64el && WKHTMLTOPDF_SHA=7ed8f6dcedf5345a3dd4eeb58dc89704d862f9cd  ;; \
    esac \
    && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.bullseye_${WKHTMLTOPDF_ARCH}.deb \
    && echo ${WKHTMLTOPDF_SHA} wkhtmltox.deb | sha1sum -c - \
    && apt-get install -y --no-install-recommends ./wkhtmltox.deb \
    && rm -rf /var/lib/apt/lists/* wkhtmltox.deb

# install latest postgresql-client
RUN echo 'deb https://apt-archive.postgresql.org/pub/repos/apt/ bullseye-pgdg main' > /etc/apt/sources.list.d/pgdg.list \
    && GNUPGHOME="$(mktemp -d)" \
    && export GNUPGHOME \
    && repokey='B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8' \
    && gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "${repokey}" \
    && gpg --batch --armor --export "${repokey}" > /etc/apt/trusted.gpg.d/pgdg.gpg.asc \
    && gpgconf --kill all \
    && rm -rf "$GNUPGHOME" \
    && apt-get update  \
    && apt-get install --no-install-recommends -y postgresql-client \
    && rm -f /etc/apt/sources.list.d/pgdg.list \
    && rm -rf /var/lib/apt/lists/*

# Install rtlcss (on Debian buster)
RUN npm install -g rtlcss

# Telefonica DNS sinkholes files.pythonhosted.org (PyPI's CDN) to a loopback
# address, so pip cannot download from the default index. Use a full PyPI mirror
# that serves files from its own domain instead.
ENV PIP_INDEX_URL=https://pypi.tuna.tsinghua.edu.cn/simple

# Antes de instlar odoo actualizamos xlswriter porque odoo instala una version vieja
RUN pip install xlsxwriter>=3.2.5

# Install Odoo
ENV ODOO_VERSION=16.0
ARG ODOO_RELEASE=latest
#ARG ODOO_SHA=1fb02a432e076dd71aca7a7611a07223919356b9
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb \
#    && echo "${ODOO_SHA} odoo.deb" | sha1sum -c - \
    && apt-get update \
    && apt-get -y install --no-install-recommends ./odoo.deb \
    && rm -rf /var/lib/apt/lists/* odoo.deb

#Cambiar uid y gid en odoo
RUN groupmod -g 1100 odoo \
  && usermod -u 1100 -g 1100 odoo

# Copy entrypoint script and Odoo configuration file
COPY ./entrypoint.sh /
COPY ./odoo.conf /etc/odoo/

# Set permissions and Mount /var/lib/odoo to allow restoring filestore and /mnt/extra-addons for users addons
RUN chown odoo /etc/odoo/odoo.conf \
    && mkdir -p /mnt/extra-addons \
    && chown -R odoo /mnt/extra-addons
VOLUME ["/var/lib/odoo", "/mnt/extra-addons"]

# Expose Odoo services
EXPOSE 8069 8071 8072

# Set the default config file
ENV ODOO_RC=/etc/odoo/odoo.conf

COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py

# Set default user when running the container
USER odoo

ENTRYPOINT ["/entrypoint.sh"]
CMD ["odoo"]

###############################################################################
############################ Fin de base image ################################
###############################################################################

FROM base-image
LABEL maintainer="Jorge Obiols <jorge.obiols@gmail.com>"

USER root

ENV ETC_DIR=/opt/odoo/etc
ENV DATA_DIR=/opt/odoo/data
ENV LOG_DIR=/var/log/odoo
ENV BKP_DIR=/var/odoo/backups
ENV ADDONS_DIR=/opt/odoo/custom-addons
ENV ODOO_RC=${ETC_DIR}/odoo.conf
RUN \
       mkdir -p ${ETC_DIR} \
    && mkdir -p ${DATA_DIR} \
    && mkdir -p ${LOG_DIR} \
    && mkdir -p ${BKP_DIR} \
    && mkdir -p ${ADDONS_DIR} \
    && chown -R odoo.odoo /opt/odoo \
    && chown -R odoo.odoo /var/odoo

# instalar el ultimo pip compatible con python 3.9 (bullseye)
RUN curl -fsSL https://bootstrap.pypa.io/pip/3.9/get-pip.py -o get-pip.py \
    && python3 get-pip.py \
    && rm get-pip.py

RUN apt-get -qq update && apt-get install -yqq --no-install-recommends \
    git python3-dev build-essential swig pkg-config zlib1g-dev liblzma-dev patch

# Odoo 16.0 nightly .debs stopped at 16.0.20261019, so the .deb lacks later
# fixes (e.g. CVE-2026-130029, odoo/odoo b5746bc "stabilize HTML normalization").
# Keep the .deb for its dependencies, but replace its code with the 16.0 branch
# from GitHub, using the same layout the .deb installs: odoo/odoo (odoo/ +
# addons/) and odoo/design-themes (theme_*), all merged into odoo/addons.
# The exact commits are recorded in /etc/odoo/odoo-commit.
#
# CVE-2026-130028 (SQL injection in read_group) has no public commit: apply the
# official advisory patch. --fuzz=0 makes the build fail if it stops applying
# (e.g. Odoo publishes the fix or changes that code), instead of silently
# shipping an unpatched image.
ARG ODOO_REF=16.0
COPY ./patches /tmp/odoo-patches
RUN set -e; \
    fetch() { \
        local repo=$1 dir=$2 sha; \
        sha="$(curl -fsSL --retry 8 --retry-delay 10 --retry-all-errors \
            -H 'Accept: application/vnd.github.sha' \
            "https://api.github.com/repos/${repo}/commits/${ODOO_REF}")"; \
        [[ "$sha" =~ ^[0-9a-f]{40}$ ]] || { echo "invalid commit sha for ${repo}: $sha"; exit 1; }; \
        curl -fSL --retry 8 --retry-delay 10 --retry-all-errors -C - \
            -o "${dir}.tar.gz" "https://codeload.github.com/${repo}/tar.gz/${sha}"; \
        mkdir "$dir"; \
        tar -xzf "${dir}.tar.gz" -C "$dir" --strip-components=1; \
        echo "${repo} ${sha}" >> /etc/odoo/odoo-commit; \
    }; \
    rm -f /etc/odoo/odoo-commit; \
    fetch odoo/odoo /tmp/odoo-src; \
    fetch odoo/design-themes /tmp/odoo-themes; \
    dst=/usr/lib/python3/dist-packages/odoo; \
    rm -rf "$dst"; \
    cp -a /tmp/odoo-src/odoo "$dst"; \
    cp -a /tmp/odoo-src/addons/. "$dst/addons/"; \
    find /tmp/odoo-themes -mindepth 1 -maxdepth 1 -type d \
        -exec test -f '{}/__manifest__.py' ';' -exec cp -a '{}' "$dst/addons/" ';'; \
    patch -d /usr/lib/python3/dist-packages -p1 --forward --fuzz=0 \
        < /tmp/odoo-patches/CVE-2026-130028.patch; \
    grep -q 'parse_read_group_spec(gb)' "$dst/models.py"; \
    rm -rf /tmp/odoo-src* /tmp/odoo-themes* /tmp/odoo-patches

# bullseye ships libxml2 2.9.10. libxml2 2.10.0+ bumps the ABI soname
# (libxml2.so.2 -> libxml2.so.16), so the Debian package can't simply be
# upgraded in place: compile libxml2 2.14.6 from source and replace the old
# lxml/libxslt (which link the old ABI) with pip wheels that bundle their own
# libxml2/libxslt, removing the vulnerable 2.9.10 from the image entirely.
# dpkg --remove --force-depends avoids apt cascading the removal into odoo
# (which depends on python3-lxml).
RUN dpkg --remove --force-depends python3-lxml libxslt1.1 libxml2 \
    && cd /tmp \
    && curl -sSL -o libxml2.tar.xz https://download.gnome.org/sources/libxml2/2.14/libxml2-2.14.6.tar.xz \
    && echo "7ce458a0affeb83f0b55f1f4f9e0e55735dbfc1a9de124ee86fb4a66b597203a  libxml2.tar.xz" | sha256sum -c - \
    && tar xf libxml2.tar.xz \
    && cd libxml2-2.14.6 \
    && ./configure --prefix=/usr --libdir=/usr/lib/x86_64-linux-gnu --without-python --with-iconv=yes --with-zlib=yes --with-lzma=yes --with-http=no --with-ftp=no --with-readline=no --with-history=no \
    && make -j"$(nproc)" \
    && make install \
    && ldconfig \
    && pip3 install --no-cache-dir "lxml==6.1.3" "lxml_html_clean==0.4.7" \
    && rm -rf /tmp/libxml2*

COPY ./requirements /req
RUN pip3 install --no-cache-dir --no-deps --use-pep517 -r /req/requirements.txt
RUN pip3 install --no-cache-dir --no-deps -r /req/odoo-argentina.txt
#RUN pip3 install -r /req/adhoc-aeroo_reports.txt
RUN rm -r /req

# crear cache para pyafipws lo necesita para actualizar desde padron y darle
# permisos para que pueda escribir desde pyafipws porque ahi hay una base
# sqlite que se usa cuando se refrescan actividades, impuestos y conceptos.
RUN mkdir /usr/local/lib/python3.9/dist-packages/pyafipws/cache
RUN chmod -R 777 /usr/local/lib/python3.9/dist-packages/pyafipws

# bajar el cifrado del cliente para evitar el error DH_KEY_TOO_SMALL
# parece que la afip tiene un cifrado debil.
RUN sed -i  "s/CipherString = DEFAULT@SECLEVEL=2/CipherString = DEFAULT@SECLEVEL=1/" /etc/ssl/openssl.cnf

# reportlab esta dando un deprecation warning por lo que lo actualizamos quitamos porque da un error en despachar desde inventario
#RUN pip3 install --no-cache-dir --upgrade reportlab>=4.4.3


USER odoo
