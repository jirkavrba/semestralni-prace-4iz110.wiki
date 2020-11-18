# Online demo verze na Heroku
[![https://semestralni-prace-4iz110.herokuapp.com/](https://img.shields.io/badge/Online%20version-Heroku-7673C0?style=for-the-badge)](https://semestralni-prace-4iz110.herokuapp.com/)

# Instalace pro lokální spuštění
0. Prerekvizity
- Ruby (projekt používá verzi 2.7.2)
- Bundler
- Postgresql databázový server
- Node.js + npm / yarn runtime
- Elasticsearch + spuštěný cluster

- Příprava postgresql databáze
```sh
# Ve výchozí konfiguraci je jméno databáze, username i password "semestralka"

# Spuštění psql pod postgres účtem (Linux)
sudo su postgres
psql

# psql> 
create database semestralka;
create user semestralka with encrypted password 'semestralka';
grant all on database semestralka to semestralka;

# Pro rails:db:migrate, kde se znovuvytváří databáze
alter user semestralka createdb;

# Vše co se týče postgresql nastaveno! :tada: 
```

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

3. Nastavení připojení k ElasicSearch clusteru (výchozí hodnota je `localhost:9200`)
```sh
export ELASTICSEARCH_URL='some-es-cluster-url'
```

4. Migrace databázových tabulek
```sh
rails db:migrate
```

5. Spuštění serveru
```sh
rails server -e development # Spustí webový server a začne poslouchat na portu 3000
```