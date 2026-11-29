FROM jobiols/odoo-jeo:17.0
LABEL maintainer="Jorge Obiols <jorge.obiols@gmail.com>"

USER root

# install wdb — master HEAD on purpose: Jorge owns the repo and wants the latest
RUN git clone --branch master --depth 1 https://github.com/jobiols/wdb.git /opt/wdb \
    && /odoo/venv/bin/pip install --no-cache-dir /opt/wdb/client \
    && rm -rf /opt/wdb

# debugpy para debugear con visual studio
RUN /odoo/venv/bin/pip install --no-cache-dir debugpy

# parche para no chequear password en debug (re-apuntado al path del venv)
RUN sed -i "s/raise AccessDenied()/pass/" /odoo/odoo-src/odoo/addons/base/models/res_users.py


USER odoo
