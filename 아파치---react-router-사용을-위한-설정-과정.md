## 문제 개요
react-router를 사용한 페이지에서 라우팅해서 들어간상황에서 새로고침시 에러페이지가 나온다.
## 왜그러냐!
react-router는 CSR이다. 맨 처음에만 index.html을 서버에서 받아오고 그 이후는 라우팅시 주소창에 url이 바뀌긴하지만 실제 서버에 요청을 보내는게아니라 내부적으로 컴포넌트가 바뀌는것. 근데 이때 새로고침을하면
index/about 이렇게 된 주소를 그대로 서버로 요청을 보내게된다. 아파치에 아무런 설정없이 그대로 사용하면 아파치는 index/about.html을 찾는데 없으니까 에러페이지가 나온다.
## 해결방안?
그래서 (내예상에)모든 요청에대해서 index.html 단하나로 응답하도록 설정하면 없는파일을 찾지않으니 괜찮고, 클라이언트도 index.html을 받아서 나머지 주소(index 이후의 /about부분)는 react-router-dom이 처리해서 라우팅을 진행하면 된다.

## 아파치 명령어들
아파치 시작 : `systemctl start apache2`<br>
아파치 재시작 : `systemctl restart apache2`<br>
아파치 상태보기 : `systemctl status apache2`<br>
아파치에서 모듈 rewrite 활성화 : `a2enmod rewrite`


## 설정파일 설정
아파치 설치된 폴더에 있는 apache2.conf 파일과

아파치 루트폴더에 있는 .htaccess 파일에서 한다.
아파치 루트폴더에 있는 .htaccess는 그 폴더 및 하위 파일들에 대해서만 설정이 되는것같으니 적절한 위치에 배치해야할것같다.

apache2.conf
```
# apache2.conf
# 우리가 배포할 루트디렉토리가 /var/www라고 가정
<Directory /var/www/>
Options Indexes FollowSymLinks MultiViews
	AllowOverride All
	Require all granted

	#react-router 설정
	RewriteEngine on
	
	RewriteCond %{REQUEST_FILENAME} -f [OR]
	RewriteCond %{REQUEST_FILENAME} -d
	RewriteRule ^ - [L]
	
	RewriteRule ^ index.html [L]
</Directory /var/www/>

```

.htaccess
```
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteCond %{REQUEST_FILENAME} !-l
  RewriteRule . /index.html [L]
</IfModule>
```

위 설정파일들을 설정해주고 .htaccess를 적절한 디렉토리에 배치한 후
`a2enmod rewrite` 로 rewrite를 활성화하고, `systemctl restart apache2`로 아파치를 재시작하면 적용이 되는듯하다. 자세한 아파치 설정은 알아보는대로 추가하겠습니다.



