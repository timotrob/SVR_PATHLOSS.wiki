**A Proposal for Path Loss Prediction in Urban Environments using Support Vector Regression**

In this repository, you can find the database used in the paper: 
[A Proposal for Path Loss Prediction in Urban Environments using Support Vector Regression](https://www.thinkmind.org/download.php?articleid=aict_2014_5_30_10099)

The database is relative to measurements performed on four Base Station (GSM network).
The files are linked by the field BTS_name.  Below are the fields description:


**1) BTSs_Data.csv**
* name : BTS name
* height:  BTS height
* lat: Latitude 
* lon: Longitude d
* elev: Terrain elevation
* band : GSM Band
* bcch:  Control Channel
* antenna: Antena Model
* azimuth: Antena Azimuth
* eirp: Equivalent isotropically radiated power (potência daERB)
* tiltEle: Electrical Tilt Angle
* tiltMec: Mechanical Tilt Angle 

**2)Measurements.csv**
* lat:  measurement Latitude  
* lon: measurement Longitude 
* elev: Terrain elevation
* dist: Distance from BTS (Km)
* horAngle:  Horzontal Angle (relative to BTS)
* vertAngle:  Vertical Angulo( relative to BTS)
* PLhata : Path loss predict by Okumura-Hata model (dB)
* attVer: Vertical attenuation predicted by the radiation pattern of the antenna
* attHor: Horizontal attenuation predicted by the radiation pattern of the antenna
* PLreal: Real loss measured in dBm (Transmitted - Received)
