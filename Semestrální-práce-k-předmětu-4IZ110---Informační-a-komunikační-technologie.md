# Webový vyhledávač

## Online demo verze na Heroku
[Odkaz](https://change-this-link.com)

## Instalace pro lokální spuštění
0. Prerekvizity
- Ruby (projekt používá verzi 2.7.2)
- Bundler
- Postgresql databázový server
- Node.js + npm / yarn runtime


1. Stažení repozitáře přes git
```sh
git clone https://github.com/jirkavrba/semestralni-prace-4iz110 # HTTPS
# nebo
git clone git@github.com:jirkavrba/semestralni-prace-4iz110 # SSH, vyžaduje mít zaregistrovaný veřejný klíč
```

2. Nainstalování závislostí
```sh
cd semestralni-prace-4iz110

# Ruby závislosti (gems)
bundle install

# Javascript závislosti
yarn install
```

3. Spuštění serveru
```sh
rails server -e development # Spustí webový server a začne poslouchat na portu 3000
```