##Fertigstellen der Basis Installation

Playbook macht folgendes:
  * Komplettes Systemupdate
  * deinstalliert nicht nötige Pakete
  * trägt den Server in check_mk ein, gemäß der environ Variable
  * wenn gefordert konfiguriert er LDAP mit Kerberos
  * wenn gefordert nutzt er die umgebungsabhängigen Nameserver, sind derzeit nur aus den devcloud Netzen erreichbar
  * wenn angegeben werden user angelegt oder wenn sie im ADS existieren wird das Homedirectory erzeugt. ggf. wird den Usern dann auch für sudo volle Rechte gegeben.
  * fina kann bei bedarf ausgeschaltet werden, **Achtung nur bei MD Servern erlaubt**
  * kann den Server am Ende direkt rebooten um alle Änderungen zu aktivieren

####Playbook Aufruf für MD Systeme
`ansible-playbook -i testsearch5-cloud.emo.freenet-rz.de, infra_rz_sbs_os_postinstall.yml -e server=testsearch5-cloud.emo.freenet-rz.de -e environ=test -e environ_dns=false`

####Playbook Aufruf für Freenet Systeme
`ansible-playbook -i testsearch5-cloud.emo.freenet-rz.de, infra_rz_sbs_os_postinstall_freenet.yml -e server=testsearch5-cloud.emo.freenet-rz.de -e environ=test`

###Parameter
Parameter | mögl. Werte | Default für MD | Default für Freenet | Erklärung
--------- | ----------- | -------------- | ------------------- | ---------
server | IP oder FQDN | kein Default | kein Default | auf diesem Server oder Servergruppe soll das Playbook ausgeführt werden
environ | dev,test,stage,git,pet,prod | kein Default | kein Default | die Umgebung des Servers, rel. für Networker und check_mk
networker_manage | skip, install | skip, außer bei prod dann install | skip, außer bei prod dann install | Installiert den EMC Networker
ads_names | Liste mit user | leere Liste | leere Liste | Liste der User die angelegt werden sollen oder deren Homeverzeichnisse anlegt
ads_install | true, false | true | false | Konfiguriert LDAP/KRB5 auf dem System
adminrights | true, false | true | false | Berechtigt den user aus ads_names per sudo alles auszuführen
environ_dns | true, false | true | false | richtet die Umgebungsabhängigen DNS Server ein, sind nur aus den Cloud Netzen erreichbar
fina_active | true, false | false | true | fina bleibt aktiv oder wird deaktiviert
reboot | yes, no | no | no | rebootet den Server nach dem Playbook, z.b. um fina zu deaktivieren oder neuen Kernel zu nutzen