# backend 部署



1. **登录服务器:**

   1. `ssh root@***.***.***.***`  

2. **创建项目目录:** 

   1. `cd /srv/`
   2. `mkdir backend`
   3. `cd backend`
   4. `git clone  https://github.com/123seven/drf_boilerplate.git`
   5. `cd drf_boilerplate`

3. **部署**

   1. `add your configuration save to etc/settings/staging.py`
   2. `echo "DJANGO_SETTINGS_MODULE=etc.settings.staging" > .env`
   3. `docker-compose build `
   4. `docker-compose up -d`  

4. **配置nginx**

   1. 先设置好域名解析

   2. `cd /etc/nginx/conf.d/`

   3. `vim api.***.com.conf` 加入如下内容,然后保存

      ```python 
      server {
              listen 80;
              server_name api.***.com;
              access_log /var/log/nginx/statistics_access.log main;
      
              client_max_body_size 4G;
              fastcgi_buffers 64 8K;
              client_body_buffer_size 1024k;
              keepalive_timeout 5;
              client_body_timeout 15;
              client_header_timeout 15;
      
              send_timeout 15;
              sendfile on;
              tcp_nopush on;
              tcp_nodelay on;
      
              location / {
                      uwsgi_pass 127.0.0.1:8589;
                      include /etc/nginx/exchange_rate_uwsgi_params;
              }
      	      location /static {
                      alias /srv/backend/static;
              }
      
      }
      ```

   4. `nginx -t`  检查配置文件

   5. `nginx -s reload`  更新配置

   

5. **数据库migrate**

   `docker exec -i -t backend_service bas`进入docker

   `cd code/src/`

   `python manage.py makemigrations` 建立migration文件

   `python manage.py migrate` migrate 文件

   