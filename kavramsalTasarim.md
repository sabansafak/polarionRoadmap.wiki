
## 1. Proje hiyerarşisi 
 
### `1.1. `Çatı ürün ailesi (TS & TF & PM)

### `1.2. `Proje kodu, proje grubu (TS1400,TF6000, PD222)

### `1.2. `Proje kodu, aviyonik proje grubu (SMKS,EGUS)

### `1.3. `Aviyonik sistem proje grubu (Control Unit, Electric Machinery, Support, Test, )

### `1.4. `Aviyonik bileşen(item) proje grubu (SW / HW / Sensor / Mechanic / Electro-Mechanic / Harness)

### `1.5. `Aviyonik bileşen kabul stratejisi proje grubu ( Sertifikasyon / Kalifikasyon / Uyum Beyanı)
#
## 2. Sertifikasyon proje kabini (örn: TS/TS1400/SMKS/CU/SW/CERT)

``Önemli: DO-178 akışı ile uyumlu yapı önerilir, bu yaklaşım takip edilebilirliği kolaylaştırır, kullanımı teşvik edecektir.``

`2.1`Konfigürasyon indeksindeki tüm SDLC datanın boş taslak workItemleri oluşturulmalı. 

``Önemli: DO-178 sect 11’e göre gruplanabilir.``

`DO-178 Bölüm 11`Software Life Cycle Data``

***

	``WorkItem=plan``

Plan for Software Aspects of Certification (PSAC) `DO-178 Bölüm 11.1 `  

Software Development Plan (SDP) `DO-178 Bölüm 11.2 ` 

Software Verification Plan (SVP) `DO-178 Bölüm 11.3 `

Software Configuration Management Plan (SCMP) `DO-178 Bölüm 11.4 `

Software Quality Assurance Plan (SQAP) `DO-178 Bölüm 11.5 ` 

``Ek planlar olursa eklenebilir``

***
	``WorkItem=standart``

Software Requirement Standard `DO-178 Bölüm 11.6 ` 

Software Design Standard `DO-178 Bölüm 11.7 ` 

Software Code Standard `DO-178 Bölüm 11.8 ` 

``Ek standartlar olursa eklenebilir``

***
	``WorkItem=highLevelRequirement, derivedHighLevelRequirement``

Software Requirements Data (SRD) `DO-178 Bölüm 11.9 `

***
	``WorkItem=softwareArchitecture, lowLevelRequirement, derivedLowLevelRequirement``

Design Description (SDD) `DO-178 Bölüm 11.10 ` 

***
	``WorkItem=sourceCode``

Source Code (SC) `DO-178 Bölüm 11.11 ` 

***
	``WorkItem=build``

Executable Object Code (EOC) `DO-178 Bölüm 11.12 ` 

***
	``WorkItem=reviewAnalysisProcedure, testCase, testProcedure``

Software Verification Cases and Procedures (SVCP) `DO-178 Bölüm 11.13 ` 

***
	``WorkItem=softwareVerificationResults``

Software Verification Results (SVR) `DO-178 Bölüm 11.14 ` 

Software Life Cycle Environment Configuration Index (SECI) `DO-178 Bölüm 11.15 ` 

Software Configuration Index (SCI) `DO-178 Bölüm 11.16 ` 

Problem Reports (PR) `DO-178 Bölüm 11.17 ` 

Software Configuration Management Records (SCMR) `DO-178 Bölüm 11.18 ` 

Software Quality Assurance Records (SQAR`DO-178 Bölüm 11.19 ` 

`11.19.1 `Independence report 
***
	``WorkItem=softwareAccomplishmentSummary``

Software Accomplishment Summary (SAS) `DO-178 Bölüm 11.20 ` 

***
	``WorkItem=traceData (Live reports)``

Trace Data `DO-178 Bölüm 11.21 ` 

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

Parameter Data Item File (PDIF) `DO-178 Bölüm 11.22 ` 

***

## 2.1. DO178 bölüm başlıklarına göre sol menu grupları

``Önemli: DO-178C akış sırasına göre, aşaması gelmemiş bölümlerin prod. ortamında disable/hidden olması değerlendirilebilir.`

### `2.1.1 ` space:**Software Planning** `DO-178 Bölüm 4`
``Önemli:  Polarionda V model planning ile farklıdır.``

### `2.1.2 ` space:Software Planning Review (SOI#1)  `EASA CM–SWCEH–002 Bölüm 4.5.1` 

### `2.1.3 ` space:**Software Development** `DO-178 Bölüm 5` 

### `2.1.3.1 ` sub-space:**Software Requirements** `DO-178 Bölüm 5.1` 

### `2.1.3.2 ` sub-space:**Software Design** `DO-178 Bölüm 5.2` 

### `2.1.3.3 ` sub-space:**Software Coding** `DO-178 Bölüm 5.3`

### `2.1.3.4 ` sub-space:**Software Integration** `DO-178 Bölüm 5.4` 

### `2.1.4 ` space:Software Development Review (SOI#2) `EASA CM–SWCEH–002 Bölüm 4.5.2` 

### `2.1.5 ` space:**Software Verification** `DO-178 Bölüm 6` 

### `2.1.6 ` space:Software Verification Review (SOI#3) `EASA CM–SWCEH–002 Bölüm 4.5.3`

### `2.1.7 ` space:**Software Configuration Management** `DO-178 Bölüm 7` 

### `2.1.8 ` space:**Software Quality Assurance** `DO-178 Bölüm 8` 

### `2.1.9 ` space:**Certification Liaison** `DO-178 Bölüm 9` 

### `2.1.10 ` space:Final Certification Software Review (SOI#4) `EASA CM–SWCEH–002 Bölüm 4.5.4` 

## 2.2. DO-178 bölüm başlıklarına sol menü içerikleri

### `2.2.1 ` Genel Ortak 
* Anasayfa ( Sürecin Input / process / review / output tanımları)
* Index
* Dashboard (canlı raporlar bu sayfada yer alabilir)

### `2.2.2 ` space:**Software Planning** `DO-178 Bölüm 4`

> plan:PSAC `DO-178 Bölüm 11.1 ` 

> plan:SDP `DO-178 Bölüm 11.2 ` 

> plan:SVP `DO-178 Bölüm 11.3 `

> plan:SCMP `DO-178 Bölüm 11.4 ` 

> plan:SQAP `DO-178 Bölüm 11.5 `

> standart:SRS `DO-178 Bölüm 11.6 `

> standart:SDS `DO-178 Bölüm 11.7 ` 

> standart:SCS `DO-178 Bölüm 11.8 ` 

### `2.2.3 ` space:**Software Planning Review (SOI#1)**

``Önemli: EASA CM–SWCEH–002 Bölüm 4.5.1.b Table 4-1` temel alınmıştır``

> liveReport:Plan for Software Aspects of Certification `DO-178 Bölüm 11.1 `
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Software Development Plan `DO-178 Bölüm 11.2 `
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Software Verification Plan `DO-178 Bölüm 11.3 `
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Software Configuration Management Plan `DO-178 Bölüm 11.4 `
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Software Quality Assurance Plan `DO-178 Bölüm 11.5 `
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Software Requirements, Design, and Code Standards `DO-178 Bölüm 11.6 `, `DO-178 Bölüm 11.7 `, `DO-178 Bölüm 11.8 `
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Tool Qualification Plans, if applicable `DO-178 Bölüm 12.2 `, `DO-178 Bölüm 12.2.3.1`
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Supplier Management Plan (may be merged with other planning documents) `EASA CM–SWCEH–002 Bölüm 15.2.2`
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Software Quality Assurance Records as applied to the planning activities `DO-178 Bölüm 4.6 `, `DO-178 Bölüm 11.19 `
>* Responsibles
>* History
>* Statistics
>* Pre-SOI#1 checklist (QA doldurur/görür)

### `2.2.4 ` space:**Software Development** `DO-178 Bölüm 5`

### `2.2.4.1 ` sub-space:**Software Requirements** `DO-178 Bölüm 5.1`

>document:SRD `DO-178 Bölüm 11.9 ` 

>* highLevelRequirement

>* derivedhighLevelRequirement

### `2.2.4.2 ` sub-space:**Software Design** `DO-178 Bölüm 5.2`

>document:SDD `DO-178 Bölüm 11.10 `

>* softwareArchitecture

>* lowLevelRequirement

>* derivedLowLevelRequirement

### `2.2.4.3 ` sub-space:**Software Coding** `DO-178 Bölüm 5.3`

>document:SC `DO-178 Bölüm 11.11 `
>* sourceCode
>document:Software Loading Procedure


### `2.2.4.4 ` sub-space:**Software Integration** `DO-178 Bölüm 5.4`

>document:EOC `DO-178 Bölüm 11.12 `

>* build

### `2.2.5 ` space:**Software Development Review (SOI#2)**

``Önemli: EASA CM–SWCEH–002 Bölüm 4.5.2.b Table 4-2` temel alınmıştır``

> liveReport:Software Requirements, Design, and Code Standards `DO-178 Bölüm 11.6 `, `DO-178 Bölüm 11.7 `, `DO-178 Bölüm 11.8 `
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:System Requirements allocated to the software    `DO-178 Bölüm 2.1.1`, `11.21.2.1`
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Source Requirements Data  `DO-178 Bölüm 11.9`
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Software Design Description   `DO-178 Bölüm 11.10`
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Source Code and software loading procedure   `DO-178 Bölüm 11.11`
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Software Verification Procedures (as applied to ED-12C / DO-178C,(Annex A, Tables A-3 through A-5) `DO-178 Bölüm 6.3.1`, `DO-178 Bölüm 6.3.2`, `DO-178 Bölüm 6.3.3`, `DO-178 Bölüm 6.3.4`, `DO-178 Bölüm 11.13`
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Software Verification Results (as applied to ED-12C / DO-178C,(Annex A, Tables A-3 through A-5) `DO-178 Bölüm 6.3.1`, `DO-178 Bölüm 6.3.2`, `DO-178 Bölüm 6.3.3`, `DO-178 Bölüm 6.3.4`, `DO-178 Bölüm 11.14`
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Software Life Cycle Environment Configuration Index (development environment aspects) `DO-178 Bölüm 11.15 `
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Problem Reports  `DO-178 Bölüm 11.17 `
>* Responsibles
>* History
>* Statistics

> liveReport:Software Configuration Management Records  `DO-178 Bölüm 7 ``DO-178 Bölüm 11.18 `
>* Responsibles
>* History
>* Statistics

> liveReport:Software Quality Assurance Records `DO-178 Bölüm 4.6 `, `DO-178 Bölüm 11.19 `
>* Responsibles
>* History
>* Statistics
>* Pre-SOI#2 checklist (QA doldurur/görür)

> liveReport:Tool Qualification data, if applicable  `DO-178 Bölüm 12.2.3`
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

### `2.2.6 ` space:**Software Verification** `DO-178 Bölüm 6 `

>document:SVCP `DO-178 Bölüm 11.13 `
>* reviewAnalysisProcedure
>* testCase
>* TestProcedure

>document:SVR `DO-178 Bölüm 11.14 `
>* softwareVerificationResults

### `2.2.7 ` space:**Software Verification Review (SOI#3)**

``Önemli: EASA CM–SWCEH–002 Bölüm 4.5.3.b Table 4-3` temel alınmıştır``

> liveReport:Source Requirements Data  `DO-178 Bölüm 11.9`
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Software Design Description   `DO-178 Bölüm 11.10`
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Source Code   `DO-178 Bölüm 11.11`
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Executable Object Code  `DO-178 Bölüm 11.12`
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Software Verification Procedures  `DO-178 Bölüm 6.3.1`, `DO-178 Bölüm 6.3.2`, `DO-178 Bölüm 6.3.3`, `DO-178 Bölüm 6.3.4`, `DO-178 Bölüm 6.3.5`, `DO-178 Bölüm 6.3.6`, `DO-178 Bölüm 11.13`
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Software Verification Results `DO-178 Bölüm 11.14`
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Software Life Cycle Environment Configuration Index (test environment) `DO-178 Bölüm 11.15 `
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Problem Reports  `DO-178 Bölüm 11.17 `
>* Responsibles
>* History
>* Statistics

> liveReport:Software Configuration Management Records  `DO-178 Bölüm 11.18 `
>* Responsibles
>* History
>* Statistics

> liveReport:Software Quality Assurance Records `DO-178 Bölüm 4.6 `, `DO-178 Bölüm 11.19 `
>* Responsibles
>* History
>* Statistics
>* Pre-SOI#4 checklist (QA doldurur/görür)

> liveReport:Tool Qualification data, if applicable  `DO-178 Bölüm 12.2.3`
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

### `2.2.8 `space:**Software Configuration Management** `DO-178 Bölüm 7 `

### `2.2.8.1 `sub-space:**Indexes** 

> > document:**Configuration Identification Index** CII `DO-178 Bölüm 7.2.1 `

> > document:SECI `DO-178 Bölüm 11.15 `

> > document:SCI `DO-178 Bölüm 11.16 `

### `2.2.8.2 `sub-space:**Requests** 

>liveReport:PR DO-178 Bölüm 7.2.3 ,``DO-178 Bölüm 11.16 `
>* Process
> > >  * non-complianceWithPlans
>* Product
> > * defect
> > > * outputDeficiency
> > > * softwareAnomalousBehaviour
>* Corrective Actions

> liveReport:CR `DO-178 Bölüm 7.2.4 `, `DO-178 Bölüm 7.2.5 `

### `2.2.8.3 `sub-space:**Reports** 

> > liveReport:**Baseline Report** BLR `DO-178 Bölüm 7.2.2 `

> > liveReport:CSAR `DO-178 Bölüm 7.2.6 `

> > liveReport:**Archive & Retrieve Index** ARI `DO-178 Bölüm 7.2.7 `

> > liveReport:**Build Release Report** BRR `DO-178 Bölüm 7.2.7 `

> > liveReport:**Software Load Report** SLR `DO-178 Bölüm 7.4 `

> > liveReport:**Environment Control Report** ECR `DO-178 Bölüm 7.5 `

### `2.2.9 `space:**Software Quality Assurance** `DO-178 Bölüm 8 `

### `2.2.9.1 `sub-space:**Audits** 

> > document:Software Audit Report 

### `2.2.9.2 `sub-space:**Deviations** 

> > document:Software Deviation Report 

### `2.2.9.3 `sub-space:**Minutes of Meetings MOM** 

> > document:Minutes of Meetings

#### `2.2.9.4 `sub-space:**Witnessing** 

> > document:Witnessing Report

#### `2.2.9.5 `sub-space:**Quality assurance Action Request QAR** 

> > liveReport:QAR

### `2.2.9.6 `sub-space:**Test Readiness Review TRR** 

> > document:TRRR

### `2.2.9.7 `sub-space:**Accomplishments** 

> > liveReport:AR

### `2.2.9.8 `sub-space:**Transition Approvals** 

> > liveReport:TAR (Definition of Done)

### `2.2.9.9 `sub-space:**Conformity** 

> > document:Software Conformity Report `DO-178 Bölüm 8.3`

### `2.2.10 `space:**Certification Liaison** `DO-178 Bölüm 9 `

### `2.2.10.1 `sub-space:**Panel** 

> > document:Software Panel Report

> > issue:swPanelIssue

### `2.2.10.2 `sub-space:**Workshop** 

> > document:Software Workshop Report

> > issue:swWorkshopRecommendations

### `2.2.10.3 `sub-space:**Authority Communication** 

> > document:Send Log

> > document:Receive Log

> > document:Status Decisions Log

### `2.2.10.4 `sub-space:**Software Accomplishment Summary SAS** 

> > document:SAS

### `2.2.11 ` space:**Final Certification Software Review (SOI#4)**

``Önemli: EASA CM–SWCEH–002 Bölüm 4.5.4.b Table 4-4` temel alınmıştır``

> liveReport:Software Verification Results `DO-178 Bölüm 11.14`
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Software Life Cycle Environment Configuration Index (test environment) `DO-178 Bölüm 11.15 `
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Software Configuration Index (test environment) `DO-178 Bölüm 11.16 `
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)

> liveReport:Problem Reports  `DO-178 Bölüm 11.17 `
>* Responsibles
>* History
>* Statistics

> liveReport:Software Configuration Management Records  `DO-178 Bölüm 11.18 `
>* Responsibles
>* History
>* Statistics

> liveReport:Software Quality Assurance Records `DO-178 Bölüm 4.6 `, `DO-178 Bölüm 11.19 `
>* Responsibles
>* History
>* Statistics
>* Pre-SOI#2 checklist (QA doldurur/görür)

> liveReport: Software Accomplishment Summary `DO-178 Bölüm 11.20`
>* Responsibles
>* History
>* Statistics
>* Review checklist (filled)