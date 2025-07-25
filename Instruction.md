## 如何伪造 Youtube 视频资源 (*.googlevideo.com)
0. 确保你的网络环境支持访问 ipv6
1. 进入 **里 Sheas Cealer**
2. 点击 **更新上游规则** 来获取最新内置规则
3. 点击 **编辑 Nginx 配置** 并把本存储库的 [nginx.conf](https://github.com/SpaceTimee/Cealing-Host/blob/main/nginx.conf) 文件中的所有内容复制进打开的文件中
4. 长按 **启动全局伪造** 来启动全局伪造
5. 点击或长按 **启动伪造** 来启动浏览器
6. 使用完别忘了点击 **停止全局伪造**，Enjoy!

7. 
http {
  server {
    server_name *.googlevideo.com;
    listen 443 ssl;
    ssl_certificate Cealing-Cert.pem;
    ssl_certificate_key Cealing-Key.pem;
    proxy_ssl_name E0;
    resolver 223.5.5.5 ipv4=off;

    location / {
      if ($http_host ~* ^(.+).googlevideo.com$) {
        proxy_pass https://$1.gvt1.com;
      }
    }
  }
}

## 如何伪造 Twitch, Niconico, DockerHub, Audiomack
1. 进入 **里 Sheas Cealer**
2. 点击 **更新上游规则** 来获取最新内置规则
3. 长按 **启动全局伪造** 来启动全局伪造
4. 启动浏览器 (通过 **启动伪造** 启动或者直接启动均可)
5. 使用完别忘了点击 **停止全局伪造**，Enjoy!

## 如何伪造 Rutube 视频资源 (*.rutube.ru)
1. 点击 **编辑本地规则** 并把本存储库的 [Cealing-Host-R.json](https://github.com/SpaceTimee/Cealing-Host/raw/main/Cealing-Host-R.json) 文件中的所有内容复制进打开的文件中
2. 点击或长按 **启动伪造** 来启动浏览器，Enjoy!