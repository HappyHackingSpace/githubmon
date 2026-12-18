# GitHubMon

[English](README.md) · Kurmancî

Platformeke bi hêz ji bo analîzkirina rêxistinên GitHubê, depoyên trend, beşdarên herî çalak û hîn bêtir.  
Bi analîtîkên pêşketî û navrûyeke bikarhêner-dost bi hêsanî li depo, bikarhêner û rêxistinan bigere.

## Taybetmendî

- 🔍 Lêgerîna bilez a depo, bikarhêner û rêxistinan
- 📊 Analîtîk û statîstîkên rêxistinan
- 🏆 Depoyên trend û beşdarên herî çalak
- 🌗 Piştgiriya temaya ronî/tarî
- 📝 Têketin bi Personal Access Token ji bo sînorên rêjeya APIyê yên bilindtir
- 🕒 Dîroka lêgerînê û lêgerînên dawî
- ⚡ Dashboard û mîhengên ku dikarin werin guhertin

## Destpêk

### Pêdivî

- [Node.js](https://nodejs.org/) (v16 an bilindtir tê pêşniyarkirin)
- npm, yarn, pnpm an bun
- (Vebijarkî) [Make](https://www.gnu.org/software/make/) ji bo kurterêyên Dockerê
- (Vebijarkî) [Docker](https://www.docker.com/) ji bo pêşxistina di containeran de

### Sazkirin

#### Sazkirina standard (pêşxistina herêmî)

1. Depoyê clone bike:
   ```bash
   git clone https://github.com/HappyHackingSpace/githubmon.git
   cd githubmon
   ```

2. Girêdayiyan saz bike:
   ```bash
   npm install
   ```

3. Guherbarên jîngehê amade bike:
   ```bash
   cp .env.example .env.local
   ```
   
   `.env.local` biguherîne û nirxên pêwîst tije bike (li [Sazkirina guherbarên jîngehê](#sazkirina-guherbarên-jîngehê) binêre)

4. Servera pêşxistinê bide destpêkirin:
   ```bash
   npm run dev
   ```

5. Di geroka xwe de [http://localhost:3000](http://localhost:3000) veke

#### Sazkirina Dockerê (alternatîf)

Heke tu Dockerê tercîh dikî:

```bash
# Clone the repository
git clone https://github.com/HappyHackingSpace/githubmon.git
cd githubmon

# Setup environment (creates .env.local)
make setup
# Edit .env.local with your credentials

# Start with Docker
make docker-dev
```

### Sazkirina guherbarên jîngehê

Ev sepan ji bo rastkirinê GitHub OAuth dixwaze. Van gavan bişopîne:

#### 1. GitHub OAuth Appekê biafirîne

1. Here [GitHub Developer Settings](https://github.com/settings/applications/new)
2. OAuth Appeke nû bi van mîhengan biafirîne:
   - **Application name**: GitHubMon (an navê ku tu tercîh dikî)
   - **Homepage URL**: `http://localhost:3000` (ji bo pêşxistinê)
   - **Application description**: Danasîneke vebijarkî
   - **Authorization callback URL**: `http://localhost:3000/api/auth/callback/github`

3. Piştî afirandina appê, **Client ID** û **Client Secret** kopî bike

#### 2. Guherbarên jîngehê mîheng bike

`.env.example` li `.env.local` kopî bike û nirxan nû bike:

```bash
# Required - Get these from your GitHub OAuth App
GITHUB_CLIENT_ID=your_github_client_id_here
GITHUB_CLIENT_SECRET=your_github_client_secret_here

# Required - Generate a random secret
NEXTAUTH_SECRET=your_random_secret_here

# Required - Your app URL
NEXTAUTH_URL=http://localhost:3000
```

Ji bo çêkirina `NEXTAUTH_SECRET`eke ewle:
```bash
openssl rand -base64 32
```

#### 3. Scopeên OAuth

Sepan van scopeên GitHubê yên hindiktirîn dixwaze:
- `read:user` - Agahiyên bingehîn ên profîla bikarhêner bixwîne
- `user:email` - Gihîştina navnîşanên emailê yên bikarhêner  
- `public_repo` - Gihîştina tenê-xwendinê ji depoyên giştî re

Ev scope prensîba kêmtirîn îmtiyazê dişopînin û bê destûrên nehewce gihîştineke ewle didin.

## Pêşxistin

### Pêşxistina herêmî (ji bo karê rojane tê pêşniyarkirin)

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server
npm run lint         # Run ESLint
```

**Avantaj:**
- ⚡ Hot reloada herî bilez
- 🔧 Debugkirina hêsan
- 💻 Entegrasyona rasterast a IDEyê

### Pêşxistina bi Dockerê (ji bo testkirina jîngeha containerê)

#### Bi Make (Linux/Mac/Git Bash)

```bash
make docker-dev              # Start development container
make docker-dev-build        # Rebuild and start (when Dockerfile changes)
make docker-dev-logs         # Show container logs
make docker-dev-down         # Stop container
```

#### Rasterast bi Docker Compose

```bash
docker compose -f docker-compose.dev.yml up              # Start
docker compose -f docker-compose.dev.yml up --build      # Rebuild and start
docker compose -f docker-compose.dev.yml logs -f         # Show logs
docker compose -f docker-compose.dev.yml down            # Stop
```

**Kengê Docker ji bo pêşxistinê bi kar bînî:**
- 🧪 Testkirina jîngeheke wekî productionê
- 🔄 Berî şandina PRan
- 🐛 Dubarekirina pirsgirêkên productionê
- 👥 Misogerkirina hevgirtinê di nav tîmê de

### Docker Production

#### Bi Make

```bash
make docker-prod         # Build and start production containers
make docker-up           # Start existing containers
make docker-down         # Stop all containers
make docker-logs         # Show production logs
make docker-restart      # Restart containers
make clean-docker        # Remove all containers and volumes
```

#### Rasterast bi Docker Compose

```bash
docker compose up --build -d     # Build and start
docker compose up -d             # Start existing
docker compose logs -f           # Show logs
docker compose down              # Stop
docker compose down -v           # Stop and remove volumes
```

### Referansa fermanên Make

| Ferman | Danasîn |
|---------|-------------|
| `make help` | Hemû fermanên berdest nîşan bide |
| `make setup` | .env.local ji mînakê biafirîne |
| `make env` | Wekî setup |
| **Pêşxistin** | |
| `make docker-dev` | Containera dev bide destpêkirin (cache bi kar tîne) |
| `make docker-dev-build` | Containera dev ji nû ve ava bike û bide destpêkirin |
| `make docker-dev-logs` | Logên containera dev nîşan bide |
| `make docker-dev-down` | Containera dev rawestîne |
| **Production** | |
| `make docker-prod` | Productionê ava bike û bide destpêkirin |
| `make docker-up` | Productionê bide destpêkirin (bê avakirin) |
| `make docker-down` | Hemû containeran rawestîne |
| `make docker-logs` | Logên productionê nîşan bide |
| `make docker-restart` | Containerên productionê ji nû ve bide destpêkirin |
| **Amûr** | |
| `make clean-docker` | Container û volumeyan jê bibe |

**Navên kurt ên berdest:** `make dev`, `make prod`, `make up`, `make down`, `make logs`, `make restart`

## Bikaranîn

- Tu dikarî sepanê bê tokena GitHubê bi kar bînî, lê sînorên rêjeyê dê kêm bin (60 daxwaz/saet)
- Ji bo hemû taybetmendiyan û sînorên bilindtir (5,000 daxwaz/saet), bi [GitHub Personal Access Token](https://github.com/settings/tokens)a xwe têkeve
- Ji bo çêkirina tokenekê:
  1. Here GitHub → Settings → Developer settings → Personal access tokens
  2. Li ser "Generate new token (classic)" bitikîne
  3. Scopeên pêwîst hilbijêre (mînak `repo`, `user`)
  4. Tokena xwe kopî bike û bi ewlehî hilîne

## Mîheng

- Navê rêxistin/bikarhêner û tokenê her dem ji rûpela Settings biguherîne
- Di navbera temayên ronî û tarî de biguherîne
- Hemû daneyên herêmî bi tikandinekê paqij bike

## Ewlehî

- Tokena te tenê di geroka te de (local storage) tê hilanîn
- Ew qet ji tu serverekê re nayê şandin
- Token piştî mehekê bi xweber têne jêbirin
- Tu dikarî her dem derkevî

## Notên li gorî platformê

### Bikarhênerên Windowsê

**Vebijêrk 1: npm rasterast bi kar bîne** (ya herî hêsan)
```powershell
npm run dev
npm run build
```

**Vebijêrk 2: Make saz bike**
```powershell
# Using Chocolatey
choco install make
```

**Vebijêrk 3: Git Bash bi kar bîne**
- Hemû fermanên `make` di Git Bash de dixebitin
- Bi Git for Windows re ji berê ve sazkirî tê

### Bikarhênerên Linux/Mac

Make bi gelemperî ji berê ve sazkirî ye. Heke ne wisa be:

```bash
# Ubuntu/Debian
sudo apt-get install build-essential

# macOS (if needed)
xcode-select --install
```

## Pêşniyarên ji bo herikîna karê pêşxistinê

### Pêşdebirê tenê / Prototîpkirina bilez
```bash
# Fast iteration
npm run dev
```

### Tîm / Testkirina amade ji bo productionê
```bash
# Ensure consistency
make docker-dev
```

### Berî bicîhkirinê
```bash
# Test production build
make docker-prod
make docker-logs
```

## Beşdarî

Beşdarî bi kêfxweşî tê pêşwazîkirin! Ji kerema xwe issueyekê veke an pull requestekê bişîne.

## Lîsans

MIT
