# Junior Turunen

**Backend-kehittäjä · Pilvi & Infrastruktuuri · API-suunnittelu**

📧 junior.turunen@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/junior-turunen-12246a208/) · [GitHub](https://github.com/Jumppuu) · [Portfolio](https://junior-dev.pages.dev)
📍 Suomi

---

## Tiivistelmä

Backend-kehittäjä ja tietotekniikan insinööriopiskelija, jolla on tuotantokokemus cloud-native-mikropalvelujen ja infrastruktuurin suunnittelusta Azuressa. Olen rakentanut skaalautuvia REST API:ja, automatisoinut CI/CD-putkilinjoja, hallinnoinut reaaliaikaisia WebSocket-kommunikaatiokerroksia sekä ylläpitänyt PostgreSQL- ja Redis-tietokantoja live-liikenteen alla.

Kokemukseni kattaa sekä Pythonin että C#:n — FastAPI-mikropalveluista .NET-sovelluksiin. Arvostan järjestelmiä, jotka ovat seurattavia, ilman käyttökatkosta deployattavia ja tiimin ylläpidettäviä.

---

## Tekniset taidot

**Pilvi & Infrastruktuuri**
Azure (Container Apps, Container Registry, PostgreSQL, Redis) · Docker · GitHub Actions · CI/CD · Automaattinen skaalaus · Nollan käyttökatkoksen deploymentit

**Backend**
Python · FastAPI · C# · .NET · REST API -suunnittelu · WebSocketit · PostgreSQL · pgvector · Redis · SQLite

**AI / ML (soveltava)**
OpenAI API · Azure AI Foundry · Tekstiembeddingt · Semanttinen haku · NLP & RAG · pgvector

**Frontend**
HTML/CSS · JavaScript · Responsiivinen suunnittelu

**Työkalut & Käytännöt**
Git · GitHub · Linux · Docker Buildx · Automaattinen testaus · Terveydenseuranta

---

## Työkokemus

### AI-kehittäjä, Backend & Infrastruktuuri *(Työharjoittelu)*
**Virtual-Dawn** · Etätyö · *Kesäkuu 2025 – Joulukuu 2025*

Suunnittelin ja operoin Unity-pohjaisen AI-pelialustan täydellisen pilvibackendin — tietokantaskeemasta deployment-putkilinjoihin.

- **Azure-arkkitehtuuri** — Otin käyttöön skaalautuvan monikontti-infrastruktuurin (Azure Container Apps, Container Registry, PostgreSQL/pgvector, Redis) automaattisella skaalauksella tukemaan reaaliaikaisia AI-hahmointeraktioita tuotantokuormalla
- **CI/CD-automaatio** — Rakensin GitHub Actions -putkilinjat Docker Buildx -välimuistilla, automaattisella integraatiotestauksella ja nollan käyttökatkoksen rolling-deploymenteilla
- **Asynkroninen mikropalvelu** — Suunnittelin FastAPI-embedding-palvelun eräkäsittelypäättepisteillä; **pienensin muistinhaun viivettä 85 %** aiempaan in-process-lähestymistapaan verrattuna
- **WebSocket-palvelukerros** — Suunnittelin reaaliaikaisen kaksisuuntaisen kommunikaation Unity-peliasakkaan ja Azure-backendin välille, käsitellen samanaikaisia AI-avatarsessioita
- **Tietokantasuunnittelu** — Toteutin PostgreSQL:n pgvector-laajennuksella korkea-dimensionaalisten vektorien tallentamiseen ja kosini-samankaltaisuushakuun; Redis matalaviiveiseen sessiovälimuistiin

*Teknologiat: Python · FastAPI · Docker · Azure · GitHub Actions · PostgreSQL/pgvector · Redis · WebSocket*

---

### Vastaava sovellusohjelmoija
**Rajakatse Fantasia Ry** · *Lokakuu 2024 – Tammikuu 2025*

- Toimitti täydellisen LARP-hahmojenhallintasovelluksen kahden hengen tiimissä aikataulussa
- Toteutti roolipohjaisen autentikoinnin (käyttäjä/admin), hahmoluontityönkulun ja tilastojen pysyvyyden

*Teknologiat: C# · WinForms · .NET*

---

### Terminaalityöntekijä
**PostNord · F9 Distribution · DHL Express** · *2018 – 2022*

Suurivolyyminen logistiikkatyö, joka vaati tarkkuutta, prosessien noudattamista ja luotettavaa tiimityötä.

---

## Koulutus

### Tietotekniikan insinööri (AMK)
**Tampereen ammattikorkeakoulu (TAMK)** · *2026 – Nyt · Kokopäiväinen*

Ohjelmistotuotanto, pilvijarjestelmät ja modernit kehityskäytännöt TAMKin pääkampuksella Tampereella.

### Ohjelmistokehittäjä (Ammatillinen perustutkinto)
**Sasky Tampereen palvelualan ammattiopisto** · *Tammikuu 2024 – Joulukuu 2025*

Ammatillinen perustutkinto ohjelmistokehityksessä, painottuen backendiin, pilvipalveluihin ja AI-järjestelmiin. Virtual-Dawn -harjoittelu oli tutkinnon käytännön harjoittelujakso.

---

## Projektit

### AI-embedding-palvelu
*Python · FastAPI · Docker · Azure · PostgreSQL/pgvector*

Erillinen asynkroninen mikropalvelu eräpäättepisteillä monikielisten tekstiembeddingien generointiin, integroitu tuotanto-RAG-putkilinjaan. Terveydenseuranta, kontaineroitu ja otettu käyttöön Azure Container Appsissa CI/CD:llä.

- **85 %:n viiveen lasku** vs. in-process-embedding
- Täydet automaattiset testit ja nollan käyttökatkoksen rolling-deploymentit GitHub Actionsin kautta

### Larpmaster
*C# · WinForms · .NET*

Täyden toiminnallisuuden asiakassovellus roolipohjaisella autentikoinnilla, hahmotietojen hallinnalla ja tilastoilla — rakennettu oikealle asiakkaalle ja toimitettu aikataulussa.

[📁 Lähdekoodi](https://github.com/Jumppuu/Larpmaster) · [▶ Demo](https://www.youtube.com/watch?v=1dE5ZidUSKw)

### Fallow Perfume — Asiakasverkkosivusto
*JavaScript · WebSocketit · Oma verkkotunnus*

Reaaliaikainen arvosteluiärjestelmä WebSocketeilla — uudet arvostelut ilmestyvät kaikille aktiivisille kävijöille heti. Täysi tuotantodeployment omalla verkkotunnuksella.

[🌐 fallowperfume.com](https://www.fallowperfume.com/)

### Tekosyy-generaattori *(Tiimiprojekti)*
*C# · REST API · SQLite · JavaScript*

REST API -pohjainen verkkosovellus, rakennettu 4 hengen tiimissä. Vastuulla API-suunnittelu ja tietokerros.

[▶ Demo](https://www.youtube.com/watch?v=kn19_iBVCeA)

---

## Kielet

- Suomi — Äidinkieli
- Englanti — Ammatillinen työskentelytaso
