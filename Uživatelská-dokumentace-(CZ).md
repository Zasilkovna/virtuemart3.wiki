Jsme velmi rádi, že jste se rozhodli dozvědět více o bezplatném pluginu, který je vyvíjen a spravován přímo Zásilkovnou. Určitě byste rádi zjistili, jaké funkce Vám náš plugin nabízí. V následujícím textu naleznete kapitoly, které obsahují nejen přehled funkcí, ale také návod, jak plugin nastavit a používat. Pusťme se tedy do toho.

# Funkce

### Instalace našeho pluginu Vám umožní:

* Doručení na výdejní místa Zásilkovny (Česká republika, Slovensko, Maďarsko a Rumunsko).
* Doručení na výdejní místa dopravců v celé Evropě.
* Automatické odesílání objednávek do Zásilkovny na jedno kliknutí.
* U každé objednávky se po odeslání do Zásilkovny automaticky zobrazí číslo zásilky s proklikem na webovou stránku s trasováním zásilky.
* Tisk štítků, včetně štítků dopravců.
* Ověření věku 18+ můžete nastavit pro každou objednávku. Při výdeji zásilky na výdejním místě bude ověřen věk zákazníka. 
* Možnost změnit výdejní místo při úpravě objednávky.

### Vaši zákazníci uvidí ve Vašem obchodě tuto změnu:

* Výběr výdejního místa v pokladně eshopu pomocí widgetu v6.

# Instalace pluginu

Připravili jsme pro Vás stručný návod, ve kterém Vám ukážeme základní nastavení, která je třeba provést, než začnete pracovat s pluginem Zásilkovna.

Nejprve je potřeba stáhnout instalační soubor zip ze [stránek Githubu](https://github.com/Zasilkovna/virtuemart3/releases/latest).

Přejděte do administrace svého obchodu. Plugin nainstalujte v sekci **rozšíření**.  

Klikněte tedy v horním menu na **Rozšíření** -> **Spravovat** -> **Instalovat**. 
![1 instalace rozšíření](images/en/1_extension_install.png)

Na stránce **Rozšíření: Instalace**, která se otevřela, přetáhněte myší stažený soubor zip na šedivou plochu nebo použijte zelené tlačítko **Nebo vyhledejte soubor**.
![1 instalace rozšíření krok 2](images/en/2_extension_install.png)

Po úspěšné instalaci pluginu se **v menu VirtueMartu** v části **Konfigurace** zobrazí položka **Packeta**.

![1 VirtueMart menu](images/en/3_virtuemart_menu.png)

# Nastavení

Chcete-li začít plugin používat, musíte projít tímto nastavením:

1. Obecné nastavení pluginu Packeta
2. Provést aktualizaci dopravců
3. Nastavení Způsobů dopravy ve VirtueMartu

## Obecné nastavení pluginu Packeta
Nyní je třeba nakonfigurovat základní nastavení pluginu v menu VirtueMartu v části **Konfigurace** položka **Packeta**.
Stránka obsahuje 3 záložky - **Objednávky** , **Konfigurace** a **Seznam dopravců**

![4 zasilkovna nastaveni](images/en/4_packeta_settings.png)

### API heslo

Zde se vyplňuje API heslo Vašeho klientského účtu v Zásilkovně. Toto heslo lze nalézt v sekci [Klientská podpora](https://client.packeta.com/support/).

![7 API](https://user-images.githubusercontent.com/57401091/161012606-784c36ec-e8ea-4cd3-a8d4-034155f21141.png)

### Odesílatel

Tento parametr vyžaduje konkrétního **Odesílatele** vytvořeného ve Vaší **klientské sekci**, který se bude využívat pro podání zásilky do našeho systému. Do tohoto pole se vyplňuje **označení** daného odesílatele, které lze nalézt v **klientské sekci**, v podsekci **Informace o uživateli** v poli [Odesílatelé](https://client.packeta.com/senders/).

![8 Označ̈ení odesílatele](https://user-images.githubusercontent.com/57401091/161013512-53e4c94f-dcb9-4771-9cbb-71a2614653c2.png)

### Dobírka
V sekci **Dobírka** se zobrazí seznam všech platebních metod, které máte v eshopu nakonfgurované. Zde je třeba vybrat ty, které jsou považovány za dobírku. U objednávek s touto platební metodou pak doběrečné zaplatí zákazník na výdejním místě.

![Dobírka](images/en/5_cod.png)

Změny v konfiguraci je potřeba uložit pomocí tlačítka **Uložit** v levé horní části stránky.

![6 Tlačítko Uložit](images/en/6_save_button.png)


## Aktualizace dopravců

Pokud chcete využívat služeb Zásilkovny naplno a nejen pro doručování na její vlastní výdejní místa, je třeba provést aktualizaci dopravců.

V menu VirtueMartu v části **Konfigurace** klikněte na **Packeta**. Na stránce **Packeta - Konfigurace** klikněte na záložku **Seznam dopravců**.
Samotnou aktualizaci spustíte pomocí tlačítka **Aktualizovat dopravce**. Pokud je vámi zadané ***API heslo správné***, ze serveru Zásilkovny se stáhne seznam všech dostupných dopravců.

![7 Aktualizace seznamu dopravců](images/en/7_carriers_update.png)

## Nastavení způsobů dopravy ve VirtueMartu

Aby se v e-shopu v pokladně zobrazovala možnost doručení Zásilkovnou, je třeba vytvořit způsoby dopravy.

V menu VirtueMartu, v sekci **Obchod** klikněte na **Způsoby dopravy**. Vytvořte nový způsob dopravy kliknutím na tlačítko **Nový**.

![8 Nový způsob dopravy](images/en/8_new_shipment_method.png)

V 1. kroku vyplňte pouze **Název dopravy** (např. Zásilkovna) a v roletce **Způsob dopravy** vyberte **Zasilkovna VM3**. Aby se nekompletně nakonfigurovaná doprava neobjevila okamžitě na eshopu, zvolte **Zveřejněno** - Ne.

Klikněte na zelené tlačítko **Použít**.

![9 Konfigurace způsobu dopravy - krok 1](images/en/9_shipment_config_1.png)

Stránka se znovu načte a zobrazí se podrobnější možnosti nastavení způsobu dopravy. V záhlaví jsou 2 záložky - **Informace o způsobu dopravy** a **Konfigurace**.
Zatímco v první jsou obecná nastavení VirtueMartu, záložka **Konfigurace** obsahuje specifická nastavení pro Zásilkovnu.

Krok 2 - klikněta na záložku **Konfigurace**.

Zde vyplňte:
- **Typ doručení**: Na výdejní místo 
- **Typy výdejních míst**: zaškrtněte obě možnosti, tzn. Výdejní místa a Z-Boxy
- **Maximální hmotnost (kg)**: maximální hmotnost, kterou lze doručit přes Zásilkovnu
- **Výchozí cena dopravy**: cena, kterou uvidí zákazník v pokladně

Další pole jsou nepovinná.

Můžete vyplnit:
- **Doprava zdarma**: hodnota objednávky, při které je doprava zdarma
- **DPH**: sazba DPH, která se bude počítat na dopravu

![10 Konfigurace způsobu dopravy - krok 2](images/en/10_shipment_config_2.png)

**Váhovým pravidlům** a **Pravidlům** cen je věnována [samostatná kapitola](#vahova-pravidla-a-pravidla-cen) dále v manuálu.

Nyní už jen zbývá zveřejnit způsob dopravy na eshopu. Klikněte na záložku **Informace o způsobu dopravy** a zvolte **Zveřejněno** - Ano.
Změny uložte pomocí tlačítka **Uložit** v levém horním rohu.

GRATULUJEME! Právě jste úspěšně nastavili způsob dopravy Zásilkovna ve VirtueMartu.

# Práce s objednávkami s dopravou Zásilkovna



# Časté dotazy

## Jaká je minimální požadovaná verze WordPress a verze PHP ?

Abychom mohli využívat moderní postupy při vývoji a funkce pluginu i nadále rozšiřovat, je potřeba plugin provozovat

## Je plugin zdarma ?

Ano. Všechny funkce pluginu jsou poskytovány zdarma. Není potřeba zakoupit žádná prémiová rozšíření.

## Chybí mi nějaká funkce, co mám dělat
Na přidávání nových funkcí průběžně pracujeme.Pokud by jste uvítali nějakou další funkci, napište nám.

Budete-li potřebovat jakkoliv pomoci s řešením problémů při používání našeho pluginu, prosím kontaktujte naši technickou podporu na [technicka.podpora@zasilkovna.cz](mailto:technicka.podpora@zasilkovna.cz). 


# Roadmap
Co chystáme:
* 
* 
* 
* 
* 
* 


<a name="vahova-pravidla-a-pravidla-cen"></a> ### Váhová pravidla a Pravidla cen
