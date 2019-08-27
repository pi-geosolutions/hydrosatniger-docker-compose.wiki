Le backend supporte à l'heure actuelle seulement des données au format hydroweb texte.
Une telle donnée ressemblera à la donnée suivante : 
```
station=BAGOE_ENV-ICE1 ;river=BAGOE;basin=NIGER;lat=12.247;lon=-6.469;ref=EGM2008;ref_value=282.58;date=2019-04-25;type=research;diff=public
#   BASSIN :  NIGER
#   RIVER :  BAGOE
#   RIVER TREE (from river to bassin) : BAGOE > BANI  >  NIGER
#   LATITUDE :  12.247
#   LONGITUDE :  -6.469
#   DISTANCE TO RIVER MOUTH [km] :  0054
#   CLOSEST RIVER LOCATION (lon, lat) :  -6.469 12.247
#   MEAN ALTITUDE [m] :  282.58
#   GEOIDAL REFERENCE :  EGM2008
#   MEAN GEOIDAL UNDULATION [m] :  29.121
#   APPROX. WIDTH (Yamazaki) [m] :  172
#   SLOPE at CLOSEST RIVER LOCATION [mm/km] :  TBD
#   SATELLITE :  ENV
#   ORBITE :  ORB35
#   RETRACKING ALGO :  ICE1
#   GDR version :  V2.1
#   BIAS APPLIED TO HEIGHT [m] :  0.
#   TRACK NUMBER : 0560
#   RANK NUMBER : 01
#   START DATE AAAA-MM-JJ :  2002-08-11
#   END DATE AAAA-MM-JJ :  2010-10-03
#   FIRST CYCLE :  8
#   LAST CYCLE :  93
#   FICHIER D ORIGINE :  BAGOE_0560-01_EGM2008.temptab cree le  2019-04-25
# citation :  http://hydroweb.theia-land.fr/
# Data file format (fields separated by semi-colon):
# (1): decimal year, (2): date = aaaa/mm/dd, (3): time = hh:mn
# (4): elevation (m), (5): standard deviation from height (m)
# (6): number high frequency measurements to compute the height, (7): cycle number
#
# undef values=9999.999 
#
2002.6122; 2002/08/11; 10:33;  283.0200;  0.0000;    1;    8
2002.8039; 2002/10/20; 10:33;  284.5370;  0.0000;    1;   10
2002.9957; 2002/12/29; 10:33;  281.2630;  0.0000;    1;   12
2003.0916; 2003/02/02; 10:33;  280.7100;  0.0190;    2;   13
2003.1875; 2003/03/09; 10:33;  280.6680;  0.0000;    1;   14
2003.4752; 2003/06/22; 10:33;  280.8670;  0.0400;    2;   17
2003.5711; 2003/07/27; 10:33;  288.7260;  0.0000;    1;   18
2003.6670; 2003/08/31; 10:33;  285.4980;  0.0000;    1;   19
2003.7628; 2003/10/05; 10:33;  288.7790;  0.0230;    2;   20
2003.8587; 2003/11/09; 10:33;  283.5400;  0.0000;    1;   21
2003.9546; 2003/12/14; 10:33;  281.9870;  0.0000;    1;   22
```