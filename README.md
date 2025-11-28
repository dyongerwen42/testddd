# Roblox Clone - Advanced Game Creation Platform

Een krachtige Roblox-achtige game creation platform gebouwd met Three.js en MongoDB.

## Features

- 🎮 **Object Picker (Toolbox)**: Kies uit verschillende objecten en modellen
- 🏗️ **Map Building**: Plaats, roteer, en schaal objecten in 3D ruimte
- 🏔️ **Terrain System**: Genereer en bewerk terrain met heightmaps
- 📍 **Terrain Markers**: Plaats spawn points, checkpoints en andere markers
- 💾 **MongoDB Backend**: Alle coordinaten en objecten worden opgeslagen in MongoDB
- 🎨 **Properties Panel**: Bewerk object properties zoals positie, rotatie, schaal, kleur en materiaal
- 🌳 **Explorer**: Hiërarchische weergave van alle objecten in je game
- 🔧 **Advanced Tools**: Select, Place, Delete, Terrain en Marker tools

## Installatie

1. **Installeer dependencies:**
   ```bash
   npm install
   ```

2. **Zet MongoDB op:**
   - Installeer MongoDB (of gebruik MongoDB Atlas)
   - Zorg dat MongoDB draait op `localhost:27017` (of pas `.env` aan)

3. **Configureer environment variabelen:**
   ```bash
   cp .env.example .env
   ```
   Pas indien nodig de `MONGODB_URI` aan in `.env`

4. **Start de server:**
   ```bash
   npm start
   ```

5. **Open je browser:**
   Ga naar `http://localhost:3000`

## Gebruik

### Game Aanmaken
1. Klik op "Create New Game"
2. Voer een naam in (alleen letters, cijfers, underscores en hyphens)
3. Optioneel: voeg een beschrijving toe
4. Klik "Create"

### Objecten Plaatsen
1. Selecteer een object uit de Toolbox (links)
2. Kies de "Place" tool (onderin)
3. Klik in de 3D viewport om het object te plaatsen
4. Gebruik R-toets om te roteren, T-toets om te schalen (na selectie)

### Objecten Bewerken
1. Selecteer het "Select" tool
2. Klik op een object om het te selecteren
3. Bewerk properties in het Properties panel (rechts)
4. Wijzigingen worden automatisch opgeslagen

### Terrain Genereren
1. Klik op "Generate Terrain" in de bottom toolbar
2. Het terrain wordt gegenereerd en opgeslagen

### Markers Plaatsen
1. Selecteer het "Marker" tool
2. Klik in de 3D viewport om een marker te plaatsen
3. Markers kunnen spawn points, checkpoints, etc. zijn

## Controls

- **Rechts klik + sleep**: Rotate camera
- **Midden klik + sleep**: Pan camera
- **Scroll**: Zoom in/out
- **R-toets**: Rotate geselecteerd object
- **T-toets**: Scale geselecteerd object
- **Delete/Backspace**: Verwijder geselecteerd object

## Database Structuur

### Games
- `name`: Unieke game naam
- `objects`: Array van objecten met x, y, z coordinaten
- `terrain`: Terrain data met heightmap
- `terrainMarkers`: Array van markers met posities

### Object Templates
- Vooraf gedefinieerde objecten die gebruikt kunnen worden
- Categorieën: basic, buildings, vehicles, decorations

## Technologie Stack

- **Frontend**: Three.js, Vanilla JavaScript
- **Backend**: Node.js, Express
- **Database**: MongoDB met Mongoose
- **Styling**: Custom CSS (Roblox-achtig design)

## API Endpoints

- `GET /api/games` - Lijst van alle games
- `POST /api/games` - Nieuwe game aanmaken
- `GET /api/games/:gameName` - Game data ophalen
- `PUT /api/games/:gameName` - Game updaten
- `DELETE /api/games/:gameName` - Game verwijderen
- `POST /api/games/:gameName/objects` - Object toevoegen
- `PUT /api/games/:gameName/objects/:objectId` - Object updaten
- `DELETE /api/games/:gameName/objects/:objectId` - Object verwijderen
- `GET /api/object-templates` - Object templates ophalen

## Development

De applicatie gebruikt ES6 modules en moderne JavaScript features. Alle objecten worden real-time opgeslagen in MongoDB wanneer ze worden geplaatst of aangepast.

## License

MIT

# testddd
