FROM nginx:1.24
RUN rm -rf /usr/share/nginx/html/*
RUN /etc/nginx/nginx.conf
COPY stat /usr/share/nginx/html/
COPY nginx.conf /etc/nginx/nginx.conf