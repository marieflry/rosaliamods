# Mod & Shader Updater (Minecraft)

Mini launcher ultra simple pour mettre à jour **.minecraft/mods** et **.minecraft/shaderpacks** à partir d’un `manifest.json` hébergé (ex: GitHub Releases). Pas de dépendances externes (sauf PyInstaller pour créer un .exe Windows).

## ✅ Ce que fait l’app
- Télécharge `manifest.json`
- Compare la version distante avec `.minecraft/mods/.pack-version.txt`
- Si déjà à jour → message “Déjà à jour ✅”
- Sinon → télécharge `mods.zip` (+ `shaderpacks.zip` si présent), vérifie SHA-256, backup, remplace, nettoie.

## 📦 Fichiers du projet
- `mod_shader_updater.py` (app Tkinter)
- `README.md`

## ▶️ Lancer en dev
```powershell
python mod_shader_updater.py
```

## 🧪 Packager en .exe Windows (PyInstaller)
1) Installer PyInstaller :
```powershell
pip install pyinstaller
```
2) Build :
```powershell
pyinstaller --onefile --noconsole --name ModShaderUpdater mod_shader_updater.py
```
Le .exe final sera dans `dist/ModShaderUpdater.exe`.

## 🧰 Utilisation (pour tes potes)
1) Télécharger `ModShaderUpdater.exe`
2) Double-cliquer
3) Vérifier le dossier `.minecraft`
4) Cliquer **Mettre à jour**
5) Ouvrir **mods** / **shaderpacks** si besoin

## ⚙️ Manifest attendu
```json
{
  "packVersion": "1.1.0",
  "modsZipUrl": "https://.../mods.zip",
  "modsZipSha256": "",
  "shaderpacksZipUrl": "https://.../shaderpacks.zip",
  "shaderpacksZipSha256": ""
}
```
- `shaderpacks*` est optionnel
- Si le SHA-256 est vide → pas de vérification

## 🧠 Notes importantes
- Le lien est **hardcodé** dans le code via `MANIFEST_URL` (modifiable en UI pour debug).
- Le zip peut contenir soit les fichiers à la racine, soit un dossier `mods/` ou `shaderpacks/`.
- Les shaderpacks `.zip` restent **.zip** (pas d’extraction individuelle).

## 🗂️ Structure recommandée sur GitHub Release
Dans ta Release, mets :
- `manifest.json`
- `mods.zip`
- `shaderpacks.zip` (optionnel)

### Récupérer les URLs “download”
Sur GitHub Release, chaque asset a une URL “Download”. Copie ces URLs et mets-les dans le manifest :
- `modsZipUrl`: URL de `mods.zip`
- `shaderpacksZipUrl`: URL de `shaderpacks.zip`
- `manifest.json`: URL de `manifest.json` (à mettre dans `MANIFEST_URL` dans le code)

---
Bon jeu 👾
