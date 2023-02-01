
## 1. Proje hiyerarşisi 
 
### `1.1. `Çatı ürün ailesi (TS & TF & PM)

### `1.2. `Proje kodu, proje grubu (TS1400,TF6000, PD222)

### `1.2. `Proje kodu, aviyonik proje grubu (SMKS,EGUS)

### `1.3. `Aviyonik sistem proje grubu (Control Unit, Electric Machinery, Support, Test, )

### `1.4. `Aviyonik bileşen(item) proje grubu (SW / HW / Sensor / Mechanic / Electro-Mechanic / Harness)

### `1.5. `Aviyonik bileşen kabul stratejisi proje grubu ( Sertifikasyon / Kalifikasyon / Uyum Beyanı)
#
## 2. Sertifikasyon proje kabini (örn: TS/TS1400/SMKS/CU/SW/CERT)

``Önemli DO178 kolaylığı sağlamak ilk hedef önerilir, kullanımı teşvik edecektir.``

`2.1`Konfigürasyon indeksindeki tüm SDLC datanın boş taslak workItemleri oluşturulmalı. 

``Önemli DO-178 sect 11’e göre gruplanabilir.``

`DO-178 Bölüm 11`Software Life Cycle Data``

***

	``WorkItem=plan``

`11.1 `  Plan for Software Aspects of Certification

`11.2 ` Software Development Plan

`11.3 `Software Verification Plan

`11.4 `Software Configuration Management Plan

`11.5 ` Software Quality Assurance Plan

``Ek planlar olursa eklenebilir``

***
	``WorkItem=standart``

`11.6 ` Software Requirement Standard

`11.7 ` Software Design Standard

`11.8 ` Software Code Standard

``Ek standartlar olursa eklenebilir``

***
	``WorkItem=highLevelRequirement, derivedHighLevelRequirement``

`11.9 ` Software Requirements Data (SRD)

***
	``WorkItem=softwareArchitecture, lowLevelRequirement, derivedLowLevelRequirement``

`11.10 ` Design Description (SDD)

***
	``WorkItem=sourceCode``

`11.11 ` Source Code (SC)

***
	``WorkItem=build``

`11.12 ` Executable Object Code (EOC)

***
	``WorkItem=reviewAnalysisProcedure, testCase, testProcedure``

`11.13 ` Software Verification Cases and Procedures (SVCP)

***
	``WorkItem=softwareVerificationResults``

`11.14 ` Software Verification Results (SVR)

`11.15 ` Software Life Cycle Environment Configuration Index 

`11.16 ` Software Configuration Index

`11.17 ` Problem Reports

`11.18 ` Software Configuration Management Records

`11.19 ` Software Quality Assurance Records

`11.19.1 `Independence report 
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

`11.21.2.2 `highLevelRequirement, derivedHighLevelRequirement <> softwareArchitecture, lowLevelRequirement

`11.21.2.3 `softwareArchitecture, lowLevelRequirement, derivedLowLevelRequirement <> sourceCode

`11.21.3 ` _Code Trace data_

`11.21.3.1 `highLevelRequirement, derivedHighLevelRequirement <> sourceCode

`11.21.4 ` _Test Case Trace Data_

`11.21.4.1 ` highLevelRequirement, derivedHighLevelRequirement <> testCase

`11.21.4.2 ` softwareArchitecture, lowLevelRequirement, derivedLowLevelRequirement<> testCase

`11.21.4.3 ` testCase <> testProcedure

`11.21.5 ` _Test Results Trace Data_

`11.21.5.1 ` highLevelRequirement, derivedHighLevelRequirement <> testRunResults

`11.21.5.2 `softwareArchitecture, lowLevelRequirement, derivedRequirement <> testRunResults
***

`11.22 ` Parameter Data Item File

***

## 2.1. DO178 bölüm başlıklarına göre sol menu grupları

``Önemli DO178 akış sırasına göre, aşaması gelmemiş bölümlerin prod. ortamında disable/hidden olması değerlendirilebilir.)``

### `2.1.1 ` space:`DO-178 Bölüm 4` **Software Planning** 
``Önemli  Polarionda V model planning ile farklıdır.``

### `2.1.2 ` space: `EASA CM–SWCEH–002 Bölüm 4.5.1` Software Planning Review (SOI#1)

### `2.1.3 ` space:`DO-178 Bölüm 5` **Software Development** 

### `2.1.3.1 ` sub-space:`DO-178 Bölüm 5.1` **Software Requirements** 

### `2.1.3.2 ` sub-space:`DO-178 Bölüm 5.2` **Software Design** 

### `2.1.3.3 ` sub-space:`DO-178 Bölüm 5.3` **Software Coding** 

### `2.1.3.4 ` sub-space:`DO-178 Bölüm 5.4` **Software Integration** 

### `2.1.4 ` space:`EASA CM–SWCEH–002 Bölüm 4.5.2` Software Development Review (SOI#2)

### `2.1.5 ` space:`DO-178 Bölüm 5` **Software Verification** 

### `2.1.6 ` space:`EASA CM–SWCEH–002 Bölüm 4.5.3` Software Verification Review (SOI#3) 

### `2.1.7 ` space:`DO-178 Bölüm 7` **Software Configuration Management** 

### `2.1.8 ` space:`DO-178 Bölüm 8` **Software Quality Assurance** 

### `2.1.9 ` space:`DO-178 Bölüm 9` **Certification Liaison** 

### `2.1.10 ` space:`EASA CM–SWCEH–002 Bölüm 4.5.4` Final Certification Software Review (SOI#4)

## 2.2. DO-178 bölüm başlıklarına sol menü içerikleri

`2.2.1 ` Genel olarak her menu grubu ana ekranı 
* Anasayfa ( Sürecin Input / process / review / output tanımları)
* Index
* Dashboard (canlı raporlar bu sayfada yer alabilir)

`2.2.2 ` space:**Software Planning**

> `11.1 ` plan:PSAC

> `11.2 ` plan:SDP

> `11.3 ` plan:SVP

> `11.4 ` plan:SCMP

> `11.5 ` plan:SQAP

> `11.6 ` standart:SRS

> `11.7 ` standart:SDS

> `11.8 ` standart:SCS

`2.2.3 ` space:**Software Planning Review (SOI#1)**

``Önemli EASA CM–SWCEH–002 Bölüm 4.5.1.b Table 4-1` temel alınmıştır``

> liveReport:Plan for Software Aspects of Certification `11.1 `
* Responsibles
* History
* Statistics
* Review checklist (filled)

> liveReport:Software Development Plan `11.2 `
* Responsibles
* History
* Statistics
* Review checklist (filled)

> liveReport:Software Verification Plan `11.3 `
* Responsibles
* History
* Statistics
* Review checklist (filled)

> liveReport:Software Configuration Management Plan `11.4 `
* Responsibles
* History
* Statistics
* Review checklist (filled)

> liveReport:Software Quality Assurance Plan `11.5 `
* Responsibles
* History
* Statistics
* Review checklist (filled)

> liveReport:Software Requirements, Design, and Code Standards `11.6 `, `11.7 `, `11.8 `
* Responsibles
* History
* Statistics
* Review checklist (filled)

> liveReport:Tool Qualification Plans, if applicable `12.2 `, `12.2.3.1`
* Responsibles
* History
* Statistics
* Review checklist (filled)

> liveReport:Supplier Management Plan (may be merged with other planning documents) `EASA CM–SWCEH–002 Bölüm 15.2.2`
* Responsibles
* History
* Statistics
* Review checklist (filled)

> liveReport:Software Quality Assurance Records as applied to the planning activities `4.6 `, `11.19 `
* Responsibles
* History
* Statistics
* Pre-SOI#1 checklist (QA doldurur/görür)

`2.2.3 ` space:**Software Development**

`2.2.3.1 ` sub-space:**Software Requirements**

> `11.9 ` document:SRD

>* highLevelRequirement

>* derivedhighLevelRequirement

`2.2.3.2 ` sub-space:**Software Design**

> `11.10 ` document:SDD

>* softwareArchitecture

>* lowLevelRequirement

>* derivedLowLevelRequirement

`2.2.3.3 ` sub-space:**Software Coding**

> `11.11 ` document:SC

> `11.11 ` document:Software Loading Procedure
>* sourceCode

`2.2.3.4 ` sub-space:**Software Integration**

> `11.11 ` document:EOC

>* build

`2.2.4 ` space:**Software Development Review (SOI#2)**

``Önemli EASA CM–SWCEH–002 Bölüm 4.5.2.b Table 4-2` temel alınmıştır``

> liveReport:Software Requirements, Design, and Code Standards `11.6 `, `11.7 `, `11.8 `
* Responsibles
* History
* Statistics
* Review checklist (filled)

> liveReport:System Requirements allocated to the software    `2.1.1`, `11.21.2.1`
* Responsibles
* History
* Statistics
* Review checklist (filled)

> liveReport:Source Requirements Data  `11.19`
* Responsibles
* History
* Statistics
* Review checklist (filled)

> liveReport:Software Design Description   `11.10`
* Responsibles
* History
* Statistics
* Review checklist (filled)

> liveReport:Source Code and software loading procedure   `11.11`
* Responsibles
* History
* Statistics
* Review checklist (filled)

> liveReport:Software Verification Procedures (as applied to ED-12B / DO-178B,(Annex A, Tables A-3 through A-5) `6.3.1`, `6.3.2`, `6.3.3`, `6.3.4`, `11.13`
* Responsibles
* History
* Statistics
* Review checklist (filled)

> liveReport:Software Verification Results (as applied to ED-12B / DO-178B,(Annex A, Tables A-3 through A-5) `6.3.1`, `6.3.2`, `6.3.3`, `6.3.4`, `11.14`
* Responsibles
* History
* Statistics
* Review checklist (filled)

> liveReport:Software Life Cycle Environment Configuration Index (development environment aspects) `11.15 `
* Responsibles
* History
* Statistics
* Review checklist (filled)

> liveReport:Problem Reports  `11.17 `
* Responsibles
* History
* Statistics

> liveReport:Software Configuration Management Records  `11.18 `
* Responsibles
* History
* Statistics

> liveReport:Software Quality Assurance Records as applied to the planning activities `4.6 `, `11.19 `
* Responsibles
* History
* Statistics
* Pre-SOI#2 checklist (QA doldurur/görür)

> liveReport:Tool Qualification data, if applicable  `12.2.3`
* Responsibles
* History
* Statistics
* Review checklist (filled)
