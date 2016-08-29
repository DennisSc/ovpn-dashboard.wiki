## How to set up openVPN Dashboard


Prerequisite is a running an patched debian "jessie" 8.3 system

`# apt-get update`<br>
`# apt-get install lighttpd`<br>
`# apt-get install php5-cgi`<br>

follow any publicly available instructions on how to enable and test fastcgi and php on lighttpd
<br>

`# apt-get install openvpn`<br>
`# apt-get install easy-rsa`<br>
`# cp -r /usr/share/easy-rsa /etc/openvpn/easy-rsa2`<br>

follow any publicly available instructions on how to set up an openvpn CA with easy-rsa
<br>
copy all files of this repository to the corresponding folders on your system

`# service openvpn restart`<br>
`# chown www-data:root /etc/openvpn/openvpn.log`<br>
`# chown www-data:root /etc/openvpn/openvpn-status.log`<br>
`# service lighttpd stop`<br>
`# service lighttpd start`<br>

browse to http://localhost
<br>
default user for admin pages is "admin/admin", and "download/download" for download page