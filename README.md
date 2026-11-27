# Database RPG

## 1. Přidejte svůj character
- začínáte na lvl 1
- začínáte na gold 0

## 2. Průzkum (SELECT)

### 2.1 Příkaz, kterým vypíšete všechny postavy a jejich classy
*Nápověda:* `SELECT name, class FROM characters;`
### 2.2 Příkaz, kterým najdete nejlepší cíl - kdo má nejvíc gold?
*Sloupce*: name, gold
### 2.3 Příkaz, kterým vypíšu všechny legendární předměty a kdo je vlastní
*Nápověda:* JOIN tří tabulek: characters, character_items, and items
*Sloupce:* character_name, item_name, rarity
### 2.4 Příkaz, kterým zjistím, co vlastní Grimjaw the Cunning (na sobě i v inventáři)
*Sloupce:* item_name, type, rarity, equipped_status, quantity

### bonus
### 2.5 Jak zjistím, kolik health potionů existuje ve světě?
*Nápověda:* `SUM(quantity)` a filtruj podle názvu předmětu nebo typu

## 3. Loupež (INSERT, UPDATE, DELETE)

### 3.1 První krádež - ukradněte "Rusty Dagger" od Sestry Beatrice a přidejte ji do svého inventáře
 
*Nápověda:*
1. Najděte character_id Sister Beatrice 
2. Najděte item_id Rusty Dagger's v jejím inventáři
3. Jestli UPDATEnete údaje nebo smažete (DELETE) a přidáte (INSERT) nový záleží na vás

### 3.2 Ukradněte si nějaké goldy od jedné z postav

### 3.3 Velká loupež - ukradněte legendární "Dragonfire Blade" od Grimjawa the Cunning

### 3.4 Equipni ukradené předměty

*Nápověda:* UPDATEni `is_equipped` z 0 na 1

### 3.5 Ukradni všechny health potiony od Sestry Beatrice

*Bonus* Jde to jedním příkaze?

### 3.6 Korunní loupež - ukradni "Crown of the Ancient Kings" od Goraka Skullcurshera


## 4. Další bonusy

### 4.1 Napište příkaz, kterým zjistím, kolik předmětů jsem ukradl, seskupené podle rarity

*Nápověda:* Může se hodit GROUP BY a COUNT()

### 4.2 Jak jsem bohatý? Napište příkaz, kterým zjistíte celkovohou hodnotu předmětů ve vašem inventáři

*Nápověda:* Může se hodit JOIN a SUM(hodnota)

### 4.3 Kdo má nejhodnotnější předmět? Napište příkaz, kterým zjistíte, kdo má item, který má největší cenu v goldech

*Sloupce:* character_name, item_name, value

### 4.4 Robin Hood - ukradni nejcennější předmět od nejbohatší postavy a dej ji nejchudšímu

### 4.5 Perfect crime
Napište séérii příkazů, které
- Ukradnou předmět jedné z postav
- Dané postavě dají "kompenzaci" v podobě lacinějšího předmětu
- Equipnete ukradnutý předmět
