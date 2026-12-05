<h1 align="center">VOT GRAFT · ERP sistemlərinin analizi və konsept dizaynı</h1>

<p align="center"><b>13 ERP tipinin müqayisə matrisi + 16 idarəetmə paneli konsepti</b><br>
Tamerlan Nəsrullayev və VOT Agency komandası · Şəki & Bakı</p>

<p align="center"><img src="vizuallar/09-vahid-erp-butun-moduller.jpg" width="900" alt="VOT GRAFT Unified ERP: bütün modullar bir ekranda"></p>

---

## Biz nə edirik?
**VOT Agency** olaraq komandamla biznes sahiblərinin gündəlik işini asanlaşdıran **rəqəmsal sistemlər** hazırlayırıq: ERP, CRM, idarəetmə panelləri və avtomatlaşdırma. ERP şirkətin bütün şöbələrini (maliyyə, anbar, HR, satış, istehsal) bir sistemdə birləşdirir. Sahibkar hər şeyi bir yerdən görür, qərarı tez verir, biznes daha tez böyüyür.

Bu repo həmin işin **analiz və dizayn mərhələsidir**. Bu analizlər üzərində **VoT GRAft ERP** adlı vahid sistem konsepti də hazırlamışıq: Qlobal Dashboard, CRM, Multi-Biznes paneli və Korporativ ERP ([təqdimat](https://github.com/nsrullayevtamerlan29-debug/dashboard-tipleri-analiz#vot-graft-erp-vahid-sistem-ideyası)).

## Bu layihə nədir?
Bir şirkət ERP sistemi seçəndə ilk sual belədir: **hansı modul nə iş görür, kimə lazımdır və bazarda hansı platformalar var?** Bu repoda iki iş var:

1. **Analiz matrisi** ([`ERP_Sistemleri_Analiz_Matrisi.xlsx`](ERP_Sistemleri_Analiz_Matrisi.xlsx)): 13 ERP tipi 3 qrupda müqayisə olunur: məqsəd, əsas modullar, nümunə platformalar və kim üçün olduğu.
2. **VOT GRAFT konsept dizaynları:** matrisdəki hər modul üçün "belə bir sistem necə görünərdi?" sualına cavab verən idarəetmə paneli vizualları.

> ℹ️ Vizuallar **konsept dizaynlardır**: Google Gemini ilə yaradılıb, işləyən proqram deyil. Ekranlardakı adlar və rəqəmlər nümunədir. Məqsəd hər modulun hansı göstəriciləri izlədiyini vizual göstərməkdir.

## Analiz matrisi: qısa baxış
| Qrup | ERP tipləri | Nümunə platformalar |
|---|---|---|
| **I. Əsas funksional modullar** | Maliyyə və mühasibatlıq · İnsan resursları və əməkhaqqı · Təchizat zənciri (SCM) · İstehsalat | SAP S/4HANA, Oracle ERP Cloud, Xero, Workday, Dynamics 365, NetSuite, Epicor |
| **II. Sektora görə** | Pərakəndə və e-ticarət · Xidmət və layihə · Logistika və nəqliyyat · Səhiyyə | NetSuite Commerce, Odoo, Deltek, Oracle OTM, Trimble, Oracle Cerner |
| **III. Arxitektura və miqyas** | Müəssisə (Tier 1) · KOB / bulud · Açıq mənbəli · Modulyar (best-of-breed) | SAP, Oracle, Odoo, ERPNext, Dolibarr, Salesforce + Workday + Xero |

---

## Konsept dizaynlar

### 💰 Maliyyə və mühasibatlıq
<img src="vizuallar/13-maliyye-idareetme-paneli.jpg" width="100%" alt="Maliyyə idarəetmə paneli">

**Maliyyə idarəetmə paneli (CFO üçün).** Ümumi gəlir, xərc, xalis mənfəət və kassadakı pul bir baxışda görünür. Altda pul axını, mənfəət-zərər hesabatı, debitor borcların yaşa görə bölgüsü (aging), kreditor borcları və büdcə, xəzinə qalıqları və valyuta riski var.

<img src="vizuallar/10-maliyye-ve-muhasibatliq.jpg" width="100%" alt="Maliyyə və mühasibatlıq modulu">

**Maliyyə və mühasibatlıq modulu (Azərbaycanca interfeys).** Pul axını analizi, gəlir artımı, büdcə planlaması (plan və fakt), kreditor və debitor borclar. **Avtomatlaşdırılmış vergi hesabatları** hissəsində ƏDV, mənfəət vergisi və digər bəyannamələrin statusu izlənir, audit hesabatı da buradan yüklənir.

### 👥 İnsan resursları və əməkhaqqı
<img src="vizuallar/01-hr-idareetme-paneli.jpg" width="100%" alt="HR idarəetmə paneli">

**HR idarəetmə paneli.** İşçi sayı, davamiyyət, istifadə olunan məzuniyyət günləri və açıq vakansiyalar yuxarıdadır. Kadr axıcılığı (turnover), performans qiymətləri, şöbələrə görə bölgü, işçilərin coğrafiyası, işə qəbul hunisi (müraciət → telefon → müsahibə → təklif), əməkhaqqı və yaxınlaşan məzuniyyətlər də görünür.

<img src="vizuallar/15-insan-resurslari-ve-emekhaqqi.jpg" width="100%" alt="İnsan resursları və əməkhaqqı">

**İnsan resursları və əməkhaqqı (Azərbaycanca interfeys).** İşçi performans balları, əməkhaqqı xərcinin aylara görə analizi (maaş, bonus, vergi), davamiyyət (iştirak edən, məzuniyyətdə olan, gecikən) və komanda üzvləri. Kiçik və orta şirkətin HR şöbəsi üçün sadə, aydın variantdır.

### 📦 Təchizat zənciri, anbar və logistika
<img src="vizuallar/03-anbar-ve-stok-erp.jpg" width="100%" alt="Anbar və stok ERP">

**Anbar və stok ERP.** Ümumi inventar dəyəri, aktiv SKU sayı, **az qalan mal xəbərdarlıqları**, inventar dövriyyəsi və anbar səmərəliliyi. Kateqoriyalara görə stok, toplama dəqiqliyi, barkod skan aktivliyi, satınalma sifarişlərinin mərhələləri (qaralama → təsdiq → yolda) və təchizat xəritəsi var.

<img src="vizuallar/08-logistika-ve-techizat-xeritesi.jpg" width="100%" alt="Logistika və təchizat xəritəsi">

**Logistika komanda mərkəzi.** Dünya xəritəsində yükdaşımaların canlı vəziyyəti, sifarişlərin icra faizi, real vaxtda stok səviyyələri, gecikən yüklər və təchizatçıların performansı. Logistika və nəqliyyat şirkətləri üçün nəzərdə tutulub.

### 🏭 İstehsalat
<img src="vizuallar/05-istehsalat-erp.jpg" width="100%" alt="İstehsalat ERP">

**İstehsalat ERP (zavod müdiri üçün).** Avadanlığın ümumi səmərəliliyi (OEE), növbədə istehsal, keyfiyyət faizi və buraxılan məhsul sayı. Mərkəzdə həftəlik **istehsal planlaması** var: hansı xətdə (Line A/B/C, CNC, robot qaynaq) hansı iş gedir. Altda keyfiyyət nəzarəti (qüsur növləri), texniki xidmət tapşırıqları və istehsal axınının sxemi göstərilir, darboğaz qırmızı ilə işarələnib.

### 🤝 CRM və satış
<img src="vizuallar/04-crm-satis-paneli.jpg" width="100%" alt="CRM satış paneli">

**CRM satış paneli.** İllik gəlir (hədəfə qarşı), aktiv lead-lər, qazanma faizi və müştərinin ömürlük dəyəri (CLV). Satış hunisi (prospekt → kvalifikasiya → təklif → danışıq → qazanılmış), müştəri seqmentləri, ən böyük müştərilər, sövdələşmələrin kanban lövhəsi və müştəri ilə ünsiyyət tarixçəsi.

<img src="vizuallar/12-crm-satis-hunisi.jpg" width="100%" alt="CRM və satış boru kəməri">

**CRM və satış boru kəməri (Azərbaycanca interfeys).** 3D satış hunisi: müraciət → kvalifikasiya → sövdələşmə → qazanılmış satış. **Azərbaycan xəritəsində bölgələrə görə satışlar**, müştəri saxlama faizi, satış nümayəndələrinin performansı, müştəri müraciətləri və avtomatlaşdırılmış kommunikasiya (e-poçt, SMS, zəng statusları).

### 📢 Marketinq və reklam
<img src="vizuallar/11-marketinq-ve-reklam-paneli.jpg" width="100%" alt="Marketinq və reklam paneli">

**Marketinq və reklam paneli.** Reklam xərci, ROAS (reklamın gəlirliliyi), saytdakı canlı trafik və dünya xəritəsində trafikin istilik xəritəsi. Platformalara görə nəticə (Meta Ads, Google Ads, TikTok Ads, e-poçt), auditoriyanın yaşı və yeri, trafik mənbələri, Meta kampaniyalarının CPA/CPC göstəriciləri və konversiya hunisi. Agentlik və onlayn biznes üçündür.

### 🗂 Layihə və xidmət idarəetməsi
<img src="vizuallar/07-layihe-ve-resurs-idareetmesi.jpg" width="100%" alt="Layihə və resurs idarəetməsi">

**Layihə və resurs idarəetməsi.** Layihənin zaman xətti (planlaşdırma → dizayn → hazırlanma → test), Gantt cədvəli, kanban lövhəsi (görüləcək → gedir → test → bitib), sprint irəliləyişi və komandanın yüklənmə faizi. Rəqəmsal agentlik kimi xidmət şirkəti üçün nəzərdə tutulub.

<img src="vizuallar/16-layihe-idareetme-erp.jpg" width="100%" alt="Layihə idarəetmə ERP">

**Layihə idarəetmə ERP.** Layihələrin tamamlanma faizi, çatdırılma KPI-ları, mərhələlər (milestones), asılılıqları və kritik yolu göstərən Gantt, kanban, komanda yükü analizi və sprint planlaması bir ekranda.

### 🧭 Rəhbərlik üçün vahid görünüş
<img src="vizuallar/14-icraci-komanda-merkezi.jpg" width="100%" alt="İcraçı komanda mərkəzi">

**İcraçı komanda mərkəzi (CEO üçün).** Şirkətin "sağlamlıq balı" (94/100), gəlir, ümumi mənfəət, EBITDA, xalis marja, əməliyyat xərcləri və ROAS. Şöbələrin hədəfə çatma faizi, aktiv layihələrin statusu (vaxtında / gecikir / qabaqda) və işçi məhsuldarlığı.

<img src="vizuallar/09-vahid-erp-butun-moduller.jpg" width="100%" alt="Vahid ERP: bütün modullar">

**Vahid ERP: bütün modullar bir ekranda.** Maliyyə, inventar, CRM, HR, layihə, istehsalat və icraçı analitika modulları mərkəzdəki ümumi idarəetmə paneli ətrafında birləşir. Bu, ERP-nin əsas ideyasıdır: hər şöbənin datası bir sistemdədir, rəhbər hamısını bir yerdən görür.

<img src="vizuallar/06-icraci-ekran-maliyye-isci-logistika.jpg" width="100%" alt="İcraçı ekran">

**İcraçı ekran: maliyyə, işçi qüvvəsi, logistika.** Üç əsas sahə üç kartda: gəlir və xalis mənfəət, aktiv işçilər və komandanın yüklənməsi, aktiv sifarişlər və qlobal inventar xəritəsi. Ofisdəki böyük monitor üçün sadələşdirilmiş görünüşdür.

### ⚙️ Avtomatlaşdırma
<img src="vizuallar/02-avtomatlasdirma-merkezi.jpg" width="100%" alt="Avtomatlaşdırma mərkəzi">

**Vahid idarəetmə paneli: avtomatlaşdırma və botlar.** Sistemlər arasında məlumat axınını göstərən iş axını (workflow) xəritəsi: ssenarilər, botlar, verilənlər bazaları, API qovşaqları. Tapşırıqların uğur faizi (99.8%) və serverin işləmə müddəti (99.999%) izlənir. ERP-ni n8n və Make kimi avtomatlaşdırma alətləri ilə birləşdirmək ideyasını göstərir.

---

## Fayllar
| Fayl / qovluq | Nədir |
|---|---|
| [`ERP_Sistemleri_Analiz_Matrisi.xlsx`](ERP_Sistemleri_Analiz_Matrisi.xlsx) | 13 ERP tipinin müqayisə matrisi |
| [`vizuallar/`](vizuallar/) | Konsept dizaynlar: veb üçün yüngül JPG |
| [`vizuallar/orijinal/`](vizuallar/orijinal/) | Eyni dizaynlar: tam ölçülü PNG (2752–2816 × 1536) |

## Əlaqəli layihələr
- [CRM sistemlərinin analizi](https://github.com/nsrullayevtamerlan29-debug/crm-sistemleri-analiz): 13 CRM tipi, 16 konsept, interaktiv demo
- [Dashboard tiplərinin analizi](https://github.com/nsrullayevtamerlan29-debug/dashboard-tipleri-analiz): 16 dashboard tipi, 18 konsept, VoT GRAft ERP təqdimatı

## Müəllif və təhsil
**Tamerlan Nəsrullayev**: VOT Agency-nin qurucusu və rəhbəri. Komandası ilə bizneslər üçün rəqəmsal sistemlər, AI avtomatlaşdırma və sosial media həlləri hazırlayır.

| Təhsil | İstiqamət | Dövr |
|---|---|---|
| **ELLIN MMC** | Proqramlaşdırma, Fullstack (Frontend və Backend): HTML/CSS, JavaScript, React, C#/.NET, REST API, SQL | 2026, davam edir |
| **Div Academy** | IT Business Analysis: SDLC, Agile/Scrum, tələblərin toplanması, BPMN, UML, Jira, SQL | 2026, davam edir |
| **Şəki Dövlət Texniki Kolleci** | Nəqliyyat vasitələrinin texniki istismarı | 2022 – 2025 |

**Hakatonlar:** Sənaye 4.0 Hakatonu (4SİM, 2026): [TƏHVİL](https://github.com/nsrullayevtamerlan29-debug/hacaton-senaye), zavod üçün AI növbə təhvili · Openwave Açıq İnnovasiya Proqramı: komanda kapitanı

## Biznesiniz üçün belə bir sistem lazımdır?
Komandamla birlikdə biznesinizin necə işlədiyini öyrənir, ehtiyacı müəyyən edir və işinizi asanlaşdıran rəqəmsal həll qururuq.
**Tamerlan Nəsrullayev**, VOT Agency · [LinkedIn](https://www.linkedin.com/in/tamerlan-nesrullayev-7a6707351) · [GitHub](https://github.com/nsrullayevtamerlan29-debug) · [votagency.info.az](https://www.votagency.info.az)
