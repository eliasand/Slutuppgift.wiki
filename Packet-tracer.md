## hårdvara
1 router  
1 switch  
1 accesspunkt kontroller
2 bärbara datorer  
2 servrar  
3 accesspunkter  
3 stationära datorer  
  
## kopplingar  
### switch
fe 0/1 till server  
fe 0/2 till server  
fe 0/3 till accesspunkt kontroller  
fe 0/4 till accesspunkt  
fe 0/5 till accesspunkt  
fe 0/6 till accesspunkt  
fe 0/10 till stationär dator  
fe 0/11 till stationär dator  
fe 0/12 till stationär dator  
ge 0/1 till router  

## IP
172.16.0.1 - router  
172.16.0.2 - switch  
172.16.0.3 - server  
172.16.0.4 - server  
172.16.0.5 - accesspunkt kontroller  
172.16.0.6 - accesspunkt  
172.16.0.7 - accesspunkt  
172.16.0.8 - accesspunkt  
172.16.0.15-19 - övrigt  
172.16.0.20-254 - DHCP  

## konfigurering
sätt DHCP till 172.16.0.20 255.255.0.0  

konfigurera AAA med:  
client name Viktors.V  
client IP 172.16.0.15  
secret Elochenergi@123  
servertype radius  

konfigurera en dator till vlan 2  
[Hjälp](https://github.com/NTIG-Umea/natverksskolan/wiki/Cisco:-Switch-IP)  

sätt accesspunkt kontrollen på vlan 2 och konfigurera den genom datorn.

##   
se om allt fungerar genom att "pinga" i terminalen med några datorer.  