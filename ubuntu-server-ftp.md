1. sudo apt-get install vsftpd --ftp서버 설치
<br>
2. sudo vi /etc/vsftpd.conf --ftp서버 설정파일 수정
<br>
-> local_enable=YES , write_enable=YES --소유자 권한을 변경
<br>
-> local_umask=022 , file_open_mode=0644 ftpd --데몬의 파일권한을 변경
<br>
3. sudo /etc/init.d/vsftpd restart --ftp서버 재시작

