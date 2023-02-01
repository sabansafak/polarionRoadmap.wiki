
## 1. Proje hiyerarşisi oluşturulmalı
 
`1.1. `Çatı proje grubu (PM & TS & TF)

`1.2. `Proje kodu alt proje grubu (TS1400,PD222)

`1.3. `Alt sistem proje grubu (MKU, EGUS)

`1.4. `Alt bileşen proje grubu (yazılım / donanım)

`1.5. `Alt bileşen kabul stratejisi proje grubu ( Sertifikasyon / Kalifikasyon / Uyum Beyanı)
#
## 2. Sertifikasyon proje container oluşturulmalı

``Önemli DO178 kolaylığı sağlamak ilk hedef önerilir, kullanımı teşvik edecektir.``

`2.1`Konfigürasyon indeksindeki tüm SDLC datanın boş taslak workItemleri oluşturulmalı. 

``Önemli DO-178 sect 11’e göre gruplanabilir.``

`DO-178 Bölüm 11`Software Life Cycle Data``

***

	``WorkItem=Plan``

`11.1 `  Plan for Software Aspects of Certification

`11.2 ` Software Development Plan

`11.3 `Software Verification Plan

`11.4 `Software Configuration Management Plan

`11.5 ` Software Quality Assurance Plan

``Ek planlar olursa eklenebilir``

***
	``WorkItem=Standart``

`11.6 ` Software Requirement Standard

`11.7 ` Software Design Standard

`11.8 ` Software Code Standard

``Ek standartlar olursa eklenebilir``

***
	``WorkItem=highLevelRequirement, derivedRequirement``

`11.9 ` Software Requirements Data

***
	``WorkItem=softwareArchitecture, lowLevelRequirement, derivedRequirement``

`11.10 ` Design Description

***
	``WorkItem=sourceCode``

`11.11 ` Source Code

***
	``WorkItem=build``

`11.12 ` Executable Object Code

***
	``WorkItem=reviewAnalysisProcedure, testCase, testProcedure``

`11.13 ` Software Verification Cases and Procedures

***
	``WorkItem=softwareVerificationResults``

`11.14 ` Software Verification Results

`11.15 ` Software Life Cycle Environment Configuration Index

`11.16 ` Software Configuration Index

`11.17 ` Problem Reports

`11.18 ` Software Configuration Management Records

`11.19 ` Software Quality Assurance Records

`11.19.1 `Indepedence report 
***
	``WorkItem=softwareAccomplishmentSummary``

`11.20 ` Software Accomplishment Summary

***
	``WorkItem=traceData (Live reports)``

`11.21 ` Trace Data

`11.21.1 ` _Full Project Trace Data_

`11.21.1.1 ` systemRequirements <> sourceCode

`11.21.2 ` _Requirement Trace Data_

`11.21.2.1 `systemRequirements <> highLevelRequirement

`11.21.2.2 `highLevelRequirement <> softwareArchitecture, lowLevelRequirement

`11.21.2.3 `softwareArchitecture, lowLevelRequirement, derivedRequirement <> sourceCode

`11.21.3 ` _Code Trace data_

`11.21.3.1 `highLevelRequirement <> sourceCode

`11.21.4 ` _Test Case Trace Data_

`11.21.4.1 ` highLevelRequirement <> testCase

`11.21.4.2 ` softwareArchitecture, lowLevelRequirement, derivedRequirement<> testCase

`11.21.4.3 ` testCase <> testProcedure

`11.21.5 ` _Test Results Trace Data_

`11.21.5.1 `softwareArchitecture, lowLevelRequirement, derivedRequirement <> testRunResults

***

`11.22 ` Parameter Data Item File

***

## 3. DO178 bölüm başlıklarına göre sol menu grupları oluşturulmalı 

``Önemli DO178 akış sırasına göre, aşaması gelmemiş bölümlerin prod. ortamında disable/hidden olması değerlendirilebilir.)``

`3.1 ` space:`DO-178 Bölüm 4` **Software Planning** 
``Önemli  Polarionda V model planning ile farklıdır.``

`3.2 ` space:SOI#1 or Planning Review ``

`3.3 ` space:`DO-178 Bölüm 5` **Software Development** 

`3.3.1 ` sub-space:`DO-178 Bölüm 5.1` **Software Requirements** 

`3.3.2 ` sub-space:`DO-178 Bölüm 5.2` **Software Design** 

`3.3.3 ` sub-space:`DO-178 Bölüm 5.3` **Software Coding** 

`3.3.4 ` sub-space:`DO-178 Bölüm 5.4` **Software Integration** 

`3.4 ` space:SOI#2 or Development Review ``

`3.5 ` space:`DO-178 Bölüm 5` **Software Verification** 

`3.6 ` space:SOI#3 or Verification Review ``

`3.7 ` space:`DO-178 Bölüm 7` **Software Configuration Management** 

`3.8 ` space:`DO-178 Bölüm 8` **Software Quality Assurance** 

`3.9 ` space:`DO-178 Bölüm 9` **Certification Liaison** 

## 4. DO-178 bölüm başlıklarına sol menü içerikleri oluşturulmalı

`4.1 ` Genel olarak her menu grubu ana ekranı 
* Anasayfa ( Sürecin Input / process / review / output tanımları)
* Index
* Dashboard (canlı raporlar bu sayfada yer alabilir)


