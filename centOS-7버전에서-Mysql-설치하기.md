## 설치
우선 CentOS 7버전부터는 MariaDB로 데이터베이스가 바뀌여서 직접 설치를 해줘야 합니다.

<pre><code>yum -y install http://dev.mysql.com/get/mysql80-community-release-el7-1.noarch.rpm </pre></code>
버전은 (mysql  Ver 8.0.13 for Linux on x86_64 (MySQL Community Server - GPL) 이렇게 확인이 되네요.

다른버전 사용하실 경우에는 다른거를 다운받으면 될거 같습니다.
<pre><code>yum -y install mysql-community-server
systemctl start mysqld
systemctl enable mysqld
mysql</pre></code>

mysql 최초 실행시  Access denied for user 'root'@'localhost' (using password: NO)라는 에러메시지가 나옵니다.

mysql 최초 설치후 root 비밀번호는 임시로 자동 생성됩니다.

자동 생성된 비밀번호는 /var/log/mysqld.log 에서 확인 가능합니다.

<pre><code>[Note] A temporary password is generated for root@localhost: ZPelHokYi3/b</pre></code>

저런 문구를 찾으면 root@localhost: 뒤쪽이 비밀번호 입니다.

mysql -uroot -p 를 입력한 후 비밀번호 입력란에 위에 임시 비밀번호를 넣으시면 됩니다.

비밀번호 변경은
<pre><code>alter user 'root'@'localhost' identified with mysql_native_password by '변경할 비밀번호';
FLUSH PRIVILEGES; //변경사항을 저장하기 위해서
</code></pre>

비밀번호를 간단하게만 하고 싶으면 보안 정책을 LOW바꿔야한다. (현재는 중간)
 <pre><code>SET GLOBAL validate_password.policy=LOW;</code></pre>

이제 다시 실행해서 mysql -uroot -p 로 들어가면 변경한 비밀번호로 들어가면 됩니다.


***
## 워크벤치랑 연동

* SSH Hostname  : (연동할 서버 ip 주소) SSH니까 ip:22 로 작성
* SSH Username  : (서버 user name) 우리는 root
* SSH Password  : (서버 password)
* SSH Key File  : (키 파일) 안넣어도 됨.
* MySQL Hostname : 127.0.0.1  
* MySQL Server Port  : 3306
* Username : (설정한 usename) 대부분 root
* Password  : (MySQL 비밀번호)
* Default Schema : 없으니까 X


***
## 외부 접속 허용
외부에서 접속해야 할 경우(보안상으로는 새로운 유저를 만드는게 좋다.) 
<pre><code>create user '[UserName]'@'[HostName]' identified by '[Password]';</pre></code>
모든 호스트 접근 하고 싶을때는 '[HostName]'자리에 '%'를 넣자

<pre><code>grant all privileges on [DatabaseName].* to '[UserName]'@'[HostName]';</pre></code>
DatabaseName자리에 *를 넣으면 모든 데이터 베이스에 모든 권한 획득

적용 확인 하려면
<pre><code>SELECT User, Host FROM mysql.user;</pre></code>




