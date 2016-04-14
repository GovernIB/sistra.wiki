[[Home]]

La instal·lació de SISTRA fonamentalment es pot realitzar de tres formes diferents:

* A partir d'una Màquina Virtual
* A partir d'un Binari (.ear)
* Compilant el codi font

Màquina Virtual 
===============
<table border=0>
<tr>
<td>
En aquest cas, ja és una instal·lació completa de SISTRA realitzada en una <a href="http://ca.wikipedia.org/wiki/M%C3%A0quina_virtual">Màquina Virtual</a>. Aquest sistema ofereix un Sistema Operatiu Linux (distribució SLAX), amb un entorn ja preconfigurat de desenvolupament (eines com java i ant) i producció (PostgreSQL i JBOSS).<br>
Podeu trobar aquestes màquines virtual en la <a href="https://github.com/GovernIB/sistra/releases">zona de releases de Sistra</a> en la següent ruta /sistra-x.y/sistra-x.y.z/vmware/slax/. Es molt recomenable llegir el document readme_ca.txt que trobareu en aquest directori ja que aquí s'explica com posar en marxa la màquina virtual.
</td>
<td>
<a href="https://github.com/GovernIB/sistra/raw/binaris/wiki_Attachments/Instal%C2%B7laci%C3%B3/attachment/ScreenShot_Maquina_Virtual.png" target="_blank"><img src="https://github.com/GovernIB/sistra/raw/binaris/wiki_Attachments/Instal%C2%B7laci%C3%B3/attachment/ScreenShot_Maquina_Virtual_Thumb.png"/></a>
</td>
</tr>
</table>

<br/>

Binari EAR
==========
Si tenim una màquina preconfigurada amb una instal.lació de Java, JBoss i una base de dades (PostgreSQL o Oracle) llavors només hem de descarregar-nos el fitxer que encapsula tota l'aplicació SISTRA (fitxer ear) i els fitxers de configuració. <br>
Podeu trobar aquests fitxers en la [zona de descarrègues de Sistra](http://sourceforge.net/projects/sistra/files/) en la següent ruta /sistra-x.y/sistra-x.y.z/bin/ dins d'un zip.<br>
Per posar-ho tot en marxa s'han de seguir les instruccions que es descriuen dins del document "Guia_Rapida_de_Instalacio_de_Sistra.pdf" que es pot trobar dins del mateix directori 'bin' o dins del subversion accedint a aquest enllaç: <B style="COLOR: #000000; BACKGROUND-COLOR: #FFFF00">FALTA LINK A DOCUMENT "Guia_Rapida_de_Instalacio_de_Sistra.pdf" DINS del TRUNK de SUBVERSION</B>.

<br/>

Compilació
==========
Aquesta forma és la que seguirem si volem desenvolupar sobre el producte o fer proves de modificació del codi font. El sistema haurà d'estar configurat amb algun [JDK de java](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (no JRE) i amb [ant](http://ant.apache.org/).<br>
Per compilar s'han de seguir les instruccions que es detallen en l'Annex del document "Guia_Rapida_de_Instalacio_de_Sistra.pdf" que es pot trobar accedint a aquest enllaç: <a href="https://github.com/GovernIB/sistra/raw/master/doc/pdf/Guia_Rapida_de_Instalacio_de_Sistra.pdf"Guia_Rapida_de_Instalacio_de_Sistra.pdf</a></B>.