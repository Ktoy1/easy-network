switch-рүү алсаас хандах тохиргоо**

switch-рүү сүлжээгээр нэвтрэхийн тулд виртуал интерфейс нээгээ

түүндээ IP хаяг өгнө.

switch> enable*

switch# configure terminal

! 1. төхөөрөмжил нэр болон домайн (ssh түлхүүр үүсгэхэд чухал хэрэгтэй) өгөх

switch(config)# hostname SW1

SW1(config)# ip domain-name local.lab

! 2. management VLAN үүсгэх болон түүнд IP хаяг өгөх
SW1(config)# vlan №\_MANAGEMENT

SW1(config-vlan)# name Management

SW1(config-vlan)# exit

SW1(config)# interface vlan №
SW1(config-if)# ip address IP\_ADDRESS\_MANAGEMENT MASKA
SW1(config-if)# no shutdown
SW1(config-if)# exit

! 3. дэд сүлжээний GATEWAY зааж өгөх буюу роутер дээрх Ip хаягийг зааж өгнө

SW1(config)# ip default-gateway IP\_GATEWAY

хэрэглэгчийн бүртгэл болон rsa түлхүүрийг үүсгэх

SW1(config)# enable secret PASSWORD

SW1(config)# username USERNAME privilege 15 secret PASSWORD\_1

SW1(config)# crypto key generate rsa

how many bits key generate rsa \[1024]: (1024, 2048, 4096)

SW1(config)# ip ssh version 2

SW1(config)# line vty 0 15

SW1(config-line)# login local

SW1(config-line)# transport input ssh

SW1(config-line)# exit

SW# write memory
