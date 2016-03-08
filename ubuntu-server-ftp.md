sudo apt-get install vsftpd --ftp서버 설치
sudo vi /etc/vsftpd.conf --ftp서버 설정파일 수정
-> local_enable=YES , write_enable=YES --소유자 권한을 변경
-> local_umask=022 , file_open_mode=0644 ftpd --데몬의 파일권한을 변경
sudo /etc/init.d/vsftpd restart --ftp서버 재시작

