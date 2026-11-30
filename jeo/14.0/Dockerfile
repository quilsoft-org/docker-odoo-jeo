FROM debian:bullseye-slim
LABEL maintainer="Jorge Obiols <jorge.obiols@gmail.com>"

SHELL ["/bin/bash", "-xo", "pipefail", "-c"]

# Generate locale C.UTF-8 for postgres and general locale data
ENV LANG=C.UTF-8

# bullseye LTS ended 2026-08-31: main stays on deb.debian.org, but its
# security pool moved to the Debian archive (deb.debian.org and
# security.debian.org now 404 on those .debs). Retries survive transient timeouts.
RUN printf 'deb http://deb.debian.org/debian bullseye main\ndeb http://archive.debian.org/debian-security bullseye-security main\n' \
        > /etc/apt/sources.list \
    && printf 'Acquire::Check-Valid-Until "false";\nAcquire::Retries "3";\nAcquire::http::Timeout "30";\n' \
        > /etc/apt/apt.conf.d/99no-check-valid-until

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
        python3-num2words \
        python3-pdfminer \
        python3-pip \
        python3-phonenumbers \
        python3-ldap \
        python3-qrcode \
        python3-renderpm \
        python3-setuptools \
        python3-slugify \
        python3-vobject \
        python3-watchdog \
        python3-xlrd \
        python3-xlwt \
        xz-utils \
        gsfonts xfonts-base \
    && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/wkhtmltopdf/releases/download/0.12.5/wkhtmltox_0.12.5-1.buster_amd64.deb \
    && echo 'ea8277df4297afc507c61122f3c349af142f31e5 wkhtmltox.deb' | sha1sum -c - \
    && apt-get install -y --no-install-recommends ./wkhtmltox.deb \
    && rm -rf /var/lib/apt/lists/* wkhtmltox.deb

# install latest postgresql-client
# bullseye-pgdg moved from apt.postgresql.org to apt-archive.postgresql.org (404 on the old host)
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

# Instalar odoo user con usuario y grupo con uid/gid 1100
RUN groupadd -g 1100 odoo && \
    useradd -u 1100 -g 1100 -d /var/lib/odoo -s /usr/sbin/nologin -r odoo

# Install Odoo
ENV ODOO_VERSION=14.0
ENV ODOO_RELEASE=latest
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb \
    && apt-get update \
    && apt-get -y install --no-install-recommends ./odoo.deb \
    && rm -rf /var/lib/apt/lists/* odoo.deb

# Copy entrypoint script and Odoo configuration file
COPY ./entrypoint.sh /
COPY ./odoo.conf /etc/odoo/

# Set permissions and Mount /var/lib/odoo to allow restoring filestore and /mnt/extra-addons for users addons
RUN chown odoo /etc/odoo/odoo.conf \
    && mkdir -p /mnt/extra-addons \
    && chown -R odoo /mnt/extra-addons
VOLUME ["/var/lib/odoo", "/mnt/extra-addons"]

# Expose Odoo services
EXPOSE 8069 8072

# Set the default config file
ENV ODOO_RC=/etc/odoo/odoo.conf

COPY wait-for-psql.py /usr/local/bin/wait-for-psql.py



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
    git \
    python3-dev build-essential patch

RUN pip3 install git+https://github.com/OCA/openupgradelib/@master

RUN apt-get install python-dev libssl-dev swig -y -qq

COPY ./requirements /req
RUN pip3 install -r /req/adhoc-odoo-argentina-ce.txt
RUN pip3 install -r /req/requirements.txt
RUN pip3 install -r /req/adhoc-aeroo_reports.txt
RUN rm -r /req

# CVE-2026-130028 (SQL injection in read_group) has no public commit for 14.0:
# apply the official advisory patch to the Odoo code installed by the .deb.
# --fuzz=0 and the grep make the build fail if it stops applying, instead of
# silently shipping an unpatched image.
COPY ./patches /tmp/odoo-patches
RUN patch -d /usr/lib/python3/dist-packages -p1 --forward --fuzz=0 \
        < /tmp/odoo-patches/CVE-2026-130028.patch \
    && grep -q 'parse_read_group_spec(gb)' /usr/lib/python3/dist-packages/odoo/models.py \
    && rm -rf /tmp/odoo-patches

# CVE-2026-130029 mitigation: lxml must run with libxml2 >= 2.10.0, but bullseye
# ships libxml2 2.9.10 (python3-lxml 4.6.3). Replace the Debian lxml/libxslt/
# libxml2 with pip wheels that bundle their own libxml2/libxslt, removing the
# vulnerable 2.9.10 from the image. Nothing else in the image links libxml2.
# dpkg --remove --force-depends avoids apt cascading the removal into odoo
# (which depends on python3-lxml). Since lxml 5.2, lxml.html.clean (used by
# odoo/tools/mail.py) lives in lxml_html_clean. Odoo 14 reads clean.defs, which
# the old lxml.html.clean exposed (it imported lxml.html.defs) but the new shim
# does not: re-export it there instead of patching Odoo, so addons that use
# clean.defs keep working too. Kept last so no later pip install can downgrade
# lxml.
RUN dpkg --remove --force-depends python3-lxml libxslt1.1 libxml2 \
    && pip3 install --no-cache-dir "lxml==6.1.3" "lxml_html_clean==0.4.7" \
    && mkdir -p /tmp/lxml-pip/DEBIAN && printf 'Package: python3-lxml\nVersion: 99:6.1.3+pip\nArchitecture: all\nMaintainer: jeo\nDescription: lxml from pip (libxml2 >= 2.10), keeps dpkg consistent\n' \
        > /tmp/lxml-pip/DEBIAN/control && dpkg-deb --build /tmp/lxml-pip /tmp/lxml-pip.deb \
    && dpkg -i /tmp/lxml-pip.deb && rm -rf /tmp/lxml-pip /tmp/lxml-pip.deb \
    && apt-mark hold python3-lxml && apt-get check \
    && echo 'from lxml.html import defs  # noqa: F401 - Odoo 14 uses clean.defs' \
        >> "$(python3 -c 'import lxml.html.clean as c; print(c.__file__)')" \
    && python3 -c "from lxml import etree; assert etree.LIBXML_VERSION >= (2, 10, 0), etree.LIBXML_VERSION" \
    && python3 -c "import odoo.tools.mail"

USER odoo

ENTRYPOINT ["/entrypoint.sh"]
CMD ["odoo"]
