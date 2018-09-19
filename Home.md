## Distributions

[nmap2csv-1.0-SNAPSHOT-.zip](https://github.com/NF1198/NmapToCSV/wiki/files/nmap2csv-1.0-SNAPSHOT-.zip)

[nmap2csv-1.0-SNAPSHOT-.tar](https://github.com/NF1198/NmapToCSV/wiki/files/nmap2csv-1.0-SNAPSHOT-.tar)

## Installation Instructions:

1. Download archive
2. Extract contents
3. Add <extracted_path>/bin to the PATH environment variable
4. try `nmap2csv exportHosts -i nmap_example.xml`

On *nix you can pipe the output to `column` to have nicely formatted output on the command line.

For example, `nmap2csv exportHosts -i nmap_example.xml | column -t -s,`

	IPv4            hostname              service          port  proto   state         product
	199.185.137.3   cvs.openbsd.org       ftp              21    tcp     open          bsd-ftpd
	199.185.137.3   cvs.openbsd.org       smtp             25    tcp     open          OpenBSD spamd
	199.185.137.3   cvs.openbsd.org       domain           53    tcp     open          ISC BIND
	199.185.137.3   cvs.openbsd.org       http             80    tcp     open          Apache httpd
	199.185.137.3   cvs.openbsd.org       icb              7326  tcp     open
	204.152.190.12  www.netbsd.org        ssh              22    tcp     open          OpenSSH
	204.152.190.12  www.netbsd.org        smtp             25    tcp     open          Postfix smtpd
	204.152.190.12  www.netbsd.org        http             80    tcp     open          Apache httpd
	204.152.190.12  www.netbsd.org        http             443   tcp     open          Apache httpd
	204.152.190.12  www.netbsd.org        supfilesrv       871   tcp     open
	204.152.190.12  www.netbsd.org        rsync            874   tcp     open
	204.152.190.12  www.netbsd.org        H.323/Q.931      1720  tcp     filtered
	204.152.190.12  www.netbsd.org        tcpwrapped       1984  tcp     open
	204.152.190.12  www.netbsd.org        ssh              2022  tcp     open          OpenSSH
	204.152.191.37  pub2.kernel.org       ftp              21    tcp     open          vsftpd or WU-FTPD
	204.152.191.37  pub2.kernel.org       ssh              22    tcp     open          OpenSSH
    ...

## Sample Nmap XML:

[nmap_example.xml](https://github.com/nmap/nmap/blob/master/zenmap/radialnet/share/sample/nmap_example.xml)

