router mikrotik 
ip address add address=8.8.8.8 netmask=255.255.255.0 interface=ether1 - добавление айпи дареса и маски и интерфейса 
 
system ssh 8.8.8.8 user=user подключение по ssh 
 
system ssh address=8.8.8.8 включить ssh 
 
ip arp print -вывод мак адресов 
 
ip address print -посмотреть айпи адреса 
 
interface print - посмоттреть интерфейсы 
 
linux 
 
chmod u+x scan.sh разрешить выполнение файла 
./scan.sh запуск bash скрипта 
ls посмотреть директорию 
nano редактировать текст документ 
cd перейти в директорию 
ip a конфиг 
cat вывод текста из файла 
su - перейти в root 
ssh user@8.8.8.8 
 
/etc/network/interfaces файл с конифгом интерфейсов 
 
/opt/unetlab/addons/qemu filezilla