<html>
    <!--This is a blank template based on Thomas Colthurst's puzzle -->
    <!-- 2025 by Thomas Colthurst -->
    <!-- Original at https://thomaswc.com/2025.html -->
    <!-- Released under a Creative Commons Share Alike with Attribution License -->
    <!-- See https://creativecommons.org/licenses/by-sa/4.0/ -->
    
    <title>Connections</title>
    <style>
        body {
  background-color: white; /* Or #fff or #ffffff */
}

.bigbut {
width:100%; height:100%; display:block;
}

.shake {
  animation: shake 0.5s;
  animation-iteration-count: 1;
}

.numCirc {
    border-radius: 70%;
    background: white; /* #fff; */
    border: 2px solid red; /* #666; */
    color: red; /* #666; */
    text-align: center;
}

.red {
  color: red;
}

.floating {
    position: fixed;
    z-index: 999;
    background-color: lightblue;
}

#fireworks {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 10000;
        }

@keyframes shake {
  0% { transform: translateX(1px) rotate(0deg); }
  10% { transform: translateX(-1px) rotate(-1deg); }
  20% { transform: translateX(-3px) rotate(1deg); }
  30% { transform: translateX(3px) rotate(0deg); }
  40% { transform: translateX(1px) rotate(1deg); }
  50% { transform: translateX(-1px) rotate(-1deg); }
  60% { transform: translateX(-3px) rotate(0deg); }
  70% { transform: translateX(3px) rotate(-1deg); }
  80% { transform: translateX(-1px) rotate(1deg); }
  90% { transform: translateX(1px) rotate(0deg); }
  100% { transform: translateX(1px) rotate(-1deg); }
}
    </style>
    <body>
        <canvas id="fireworks"></canvas>
<div class="floating">
   Make 45 groups of 45!  (By combining two at a time.) &nbsp;
   Score: <span id="score">0</span> &nbsp; Mistakes: <span id="mistakes">0</span> &nbsp;
    <button type="button" id="deselect" style="" disabled onclick="deselect()">Deselect</button>
</div>
<div style="padding-top: 16px; position: absolute" id="board"></div>

    </body>
        <script>
        // Bugs: 
        // 1) Unicode not rendering properly inside buttons on Chrome.
        // Feature requests:
        // 1) Don't penalize already guessed.
        
        // Globals
        const M = 45;  // Board size
            
        var score = 0;
        var mistakes = 0;
        
        var selected = 0;  // The currently selected button, if any.
        
        var wordlist = [];  // Actually, a list of (word, category) pairs
    

        // CATEGORIES HERE: Write category name and accompanying words in the spaces below. 
        
        var cats = {};
            
            
            // #1.  
            cats ["Nasjonalretter"] = ["Fårikål","Stekt flesk","Kjøttboller","Haggis","Paella","Empanadas","Vegemite","Belgiske vafler","Poutine","Dumpling","Pekin duck","Baguette","Bratwurst","Doner kebab","Gyros","Gulasj","Satay","Falafel","Pizza","Sushi","Miso suppe","Bibimbap","Tabbouleh","Taco","Gallo pinto","Ceviche","Bacalhau","Blini","Pirohy","Tortilla de patatas","Churro","Surstrømning","Fondue","Raclette","Fufu","Baklava","Pølse i brød","Spam","Couscous","Pho","Pilaf","Borcht","Fungee","Kjøttpai","Dolma"];
            
            // #2
            cats ["Ikeamøbler"] =["Billy","Kallax","Pax","Ivar","Eket","Hyllis","Omar","Kleppstad","Småstad","Trofast","Bissa","Hemnes","Malm","Nordli","Koppang","Brimnes","Havsta","Rudstad","Baggebo","Mosslanda","Bergshult","Nissafors","Ektorp","Klippan","Søderhamn","Landskrona","Morabo","Holmsund","Nyhamn","Dyvlinge","Mydal","Tuffing","Fyresdal","Neiden","Sagstua","Leirvik","Micke","Trotten","Skruvsta","Ekedalen","Norden","Vejmo","Kragsta","Nesna","Gladom"];
            
            // #3.  
            cats ["Munch Malerier"] = ["Skrik","Madonna","Pikene på broen","Vampyr","Det syke barn","Solen","Livets dans","Pubertet","Angst","Aske","Kyss","Melankoli","Sjalusi","Løsrivelse","Kvinnen i tre stadier","To mennesker","Rød villvin","Aften på Karl Johan","Fortvilelse","Måneskinn","Stormen","Døden i sykehusværelset","Ved dødssengen","Arv","Den døde mor og barnet","Søster Inger i svart og fiolett","Piken på sengekanten","Dagen derpå","Vårdag på Karl Johan","Natt i Saint Cloud","Inger på stranden","Selvportrett med sigarett","Selvportrett mellom klokken og sengen","Selvportrett i helvete","Selvportrett med vinflaske","Selvportrett etter spanskesyken","Vinter i Kragerø","Fruktbarhet","Stjernenatt","Historien","Arbeiderne på hjemmevei","Galopperende hest","Badende menn","Marats død","Mennesker på stranden"];

            // #4.  
            cats ["Norske forfattere"] = ["Arne Brimi","Eyvind Hellstrøm","Henrik Ibsen","Knut Hamsun","Bjørnstjerne Bjørnson","Sigrid Undset","Alexander Kielland","Jonas Lie","Amalie Skram","Camilla Collett","Ludvig Holmberg","Ivar Aasen","Tarjei Vesaas","Arnulf Øverland","Inger Hagerup","Jon Fosse","Karl Ove Knausgård","Jostein Gaarder","Per Petterson","Maja Lunde","Ingvar Ambjørnsen","Jørn Lier Holst","Anne Holt","Gunnar Stålesen","Karin Fossum","Thorbjørn Egner","Anne-Cath. Vestly","Alf Prøysen","Margit Sandemo","Thor Heyerdahl","Åsne Seierstad","Fridtjof Nansen","Knut Nærum","Jon Almaas","Harald Eia","Else Kåss Furuseth","Lars Monsen","Petter Northug","Therese Johaug","Aksel Lund Svindal","Ole Einar Bjørndalen","Cecilia Brækkhus","John Arne Riise","Anders Aaukland","Sophie Elise Isachsen"];
            
            // #5
            cats ["Norske atleter"] = ["Jo Nesbø","Johan Grøttumsbråten","Berit Mørdre","Emil Martinsen Lilleberg","Helge Løvland","Egil Danielsen","Harald Grønningen","Grete Waitz","Steinar Amundsen","Yngvar Bryn","Tarjei Bø","Ole Østmo","Johannes Klæbo","Marit Bjørgen","Bjørn Dæhlie","Johannes Tingnes Bø","Kjetil Aamodt","Mats Zuccarello","Sonja Henie","Martin Johnsrud Sundby","Fred Børre Lundberg","Birger Ruud","Magnar Solberg","Anna Odine Strøm","Lasse Kjus","Ivar Formo","Stian Solberg","Einar Liberg","Katrine Lunde","Olaf Tufte","Albert Helgerud","Camilla Herrem","Marit Malm Frafjord","Johan Anker","Håkon Barfod","Jon Rønningen","Andres Thorkildsen","Jacob Ingebritsen","Frank Hansen","Karsten Warholm","Nora Mørk","Gro Espeseth","Martin Ødegaard","Ole Gunnar Solskjær","Alf Inge Haaland"];

            // #6
            cats ["Freiaprodukter"] = ["Mandelstang","Riegel","Kong Haakon","Firkløver","Monolit","Kvik linsj","Non Stop","Daim","Solbærtoddy","Fruktnøtt","Toppris","Krokanrull","Påskeegg","Tigersjokolade","Smil Mint","Gullruter","Perle Hasselnøtt","M","Påske venner","Rock en Rull","Mini Egg","Snøballer","Snømann","Buste-Per","Helnøtt","Kronpronsesse Martha","Melkehjerter","Melkerull","Eventyrpose","Walters Mandler","Milkins","Appelsingele","Mokkabønner","Biscoff","Boble","Melkesjokolade","Appelsin og havsalt","Peanøttklubbe","Melkeknapper","Twist","Premium hjerter","Gode ønsker","Nissekompiser","Bakepulver","Vaniljesukker"];

             // #7.  
             cats ["Utgått småis"] = ["Sjokokirs","Kaptein Sabeltann","Tennis","Kjempe-Nonstop","Manchester United","Oreo","Japp","Friskis Melon","Løve","Sorbetto Bringebær","Flonaldo","Mobil","Cola","Champis","Svalbar","Myggen","Murre","HatTrick","IcePod","Corny","Creme sommerbær","Rød julebrus","Ninja","Vaniljepinne","Poppis","Creme cappuchino","Freia smil","Haaland","Flipper","Pin-Up","Elias","Royal Hjerte","Drillo","Smash","Smørbukk","Sitting Bull","Solstick","Maltesers","Dumle","Twix","Sunrise","Cool Fisk","Space gun","Opal Fruits","Tyrkisk Peber Hot Ice"];
             
             // #8.  
             cats ["Fiksjonelle steder"] = ["Gotham","Atlantis","Galtvort","Arendelle","Gåseby","Panem","Narnia","Hawkins","Tatooine","Asgard","Hobsyssel","Hundremeterskogen","Kløvendal","Mordor","Coruscant","Sunnydale","Vinterfall","Gondor","Gallifrey","Springfield","Metropolis","Wakanda","Bikini Bottoms","Oz","Westeros","Smallville","Whoville","Distrikt 12","Naboo","Rohan","Genovia","Themyscira","Krypton","Moria","Blåfjell","Silent Hill","Azkaban","Latveria","Andeby","Flåklypa","Skomakergata","Kardemommeby","Hakkebakkeskogen","Soria Moria Slott","Utrøst"];

              // #9.  
              cats ["Kjente dyreindivider"] = ["Dolly","Laika","Koko","Hachico","Cher Ami","Sergant Stubby","Julius","Grumpy Cat","Keiko","Togo","Secretariat","Feliscette","Ham the astrochimp","Alex","Nim Chimpsky","Ensomme George","Wojtek","Sergeant Reckless","Unsinkable Sam","Old Abe","Greyfriars Bobby","Trakr","Paul the octopus","Bart the bear","Rin Tin Tin","Crystal the monkey","Jumbo","Pesto","Freya","Hvaldimir","Baucephalus","Gabe the dog","Nils Olav","Marengo","Old Whiskers","Larry","Guy the gorilla","Tilikum","Just Nuisance","Punxsutawney Phil","Abul-Abbas","Mike the headless chicken","Roy ans Silo","Balto","Doug the pug"];
              
              // #10.
              cats ["...museum/museet"] = ["Munch","Fram","Vikingtid","Kon Tiki","Astrup Fernley","Norsk jernbane","Preus","Naturhistorisk","Norsk olje","Marine","Norges hjemmefront","Svalbard","Vigelands","Hvalfangst","Hurtigrute","IBSEN","Jødisk","Norsk luftfart","Ski","Trondheim kunst","Skoltesamisk","Bergens tekniske","Bryggens","By","Drammens","Historisk","Lofoten tørrfisk","Norsk bergverk","Norsk teknisk","Petter Dass","Bergens sjøfart","Hallingdal","Nasjonal","Norsk folke","Lofotr viking","Universitets","Norsk bre","Lillehammer kunst","Norsk maritimt","Norges olympiske","Det hanseatiske","Norges arktiske universitet","NTNU vitenskap","Slottsfjell","Aluminiums"];
              
              // #11. 
              cats ["Skikkelser og dyr fra norrøn mytologi"] = ["Angerboda","Balder","Bil","Brage","Durin","Dvalin","Fenrisulven","Frigg","Frøy","Frøya","Gerd","Gyme","Heimdall","Hel","Skuld","Loke","Midgardsormen","Mime","Naglfare","Njord","Odin","Rimne","Rån","Sigyn","Siv","Skade","Surt","Tor","Trym","Ull","Tyr","Utgard-Loke","Yme","Urd","Gullfakse","Gyllenbuste","Heidrun","Hugin","Munin","Nidhogg","Ratatosk","Rimfakse","Sleipner","Særimne","Tanngrisner"];
              
              // #12.  
              cats ["Restauranter i Kristiansand"] = ["Bønder i Byen","Tilstede mat og mer","Smag og Behag","Sjøhuset","La Famiglia","Håndverkeren","Dronningen","Onigiri cafe","Hos Moi","Royal Ankor Khmer Kitchen","Hos Naboen","Teateret","Sham","Slakter Sørensen","Yips","Bellini","Herlig Land","Le Monde Tapas","Le s Kitchen","The Royal Corner","Kunstsilo Brasseri","Burger Bangs","Rett i Garnet","Bakgården Bar","Los Tacos","Patricks Pub","Skagen Pub","Amigos","Mother India","Grenseløs","Restaurant Østen","Mercado","Snadderkiosken","Havsalt","Piri Piri","Flua Pizza","Indian Garden","Monsoon","Saigon Nam Nam","Will.i.juice","HT sushi","Bellas Burrito","Sabi Sushi","Rasmus Tallaksen","Victoria Pub"];
              
              // #13.  
              cats ["Flagget er rødt hvitt og blått"] = 
["Australia","Kambodsja","Chile","Costa Rica","Kroatsia","Cuba","Tsjekkia","Den dominikanske republikk","Fiji","Frankrike","Island","Laos","Liberia","Cincinnati","Nepal","Nederland","New Zealand","Nord Korea","Norge","Panama","Paraguay","Russland","Samoa","Serbia","Slovakia","Slovenia","Thailand","Storbritannia","USA","Færøyene","Chicago","Taiwan","Arkansas","Hawaii","Ohio","Tennessee","Texas","Washington DC","Georgia","Iowa","Mississippi","Missouri","Amerikansk Samoa","Wyoming","Cayman Islands"];
              
              // #14.  
              cats ["Flagget inneholder fargen grønn"] = ["Afghanistan","Algerie","Aserbajdsjan","Belarus","Benin","Bolivia","Brasil","Bulgaria","Burkina Faso","Burundi","De forente arabiske emirater","Dominica","Elfenbenkysten","Eritrea","Etiopia","Ghana","Guinea","Guyana","India","Iran","Irland","Italia","Jamaica","Jordan","Kamerun","Kenya","Kuwait","Madagaskar","Marokko","Mauritania","Mexico","Mosambik","Myanmar","Nigeria","Pakistan","Portugal","Saint Kitts og Nevis","Saudi Arabia","Seychellene","Sierra Leone","Sør-Afrika","Turkmenistan","Ungarn","Washington","Bangladesh"];
              
              // #15
              cats ["Norske monarker"] = ["Harald Hårfarge","Eirik Blodøks","Håkon den Gode","Harald Gråfell","Håkon Sigurdsson","Olav Tryggvasson","Olav den hellige","Håkon Eriksson","Alfiva","Svein Alfivason","Magnus den gode","Harald Hardråde","Magnus Haraldsson","Olav Kyrre","Håkon Magnusson Toresfostre","Magnus Berrføtt","Olav Magnusson","Øystein Magnusson","Sigurd Jorsalfare","Magnus Blinde","Harald Gille","Sigurd Slembe","Sigurd Munn","Inge Krokrygg","Håkon Herdebrei","Sverre Sigurdsson","Guttorm Sigurdsson","Erling Steinvegg","Inge Bårdsson","Margrete Valdemarsdotter","Erik av Pommern","Kristoffer av Bayern","Karl Knutsson Bonde","Hans","Christian Fredrik","Karl II","Karl Johan","Oscar","Haakon VII","Olav V","Harald V","Christian","Frederik","Øystein Haraldsson","Haakon VIII"];
              
              // #16
              cats ["Knutsen og Ludvigsen sanger"] = ["Knutsens morgenvise","Tonevise","Matpakkespisevise","Togvise","Funetrall","Konduktørens vise","Grevling i taket","Apen og enmannsorkesteret","Herbarievise","Sjørøverkapteinen Knutsen","Bestefar skulle ut å fri","Ikke tigge","Det store dyrets dansevise","Rallare Svendsson","Knipetango","Mus i brødboksen","Ikke hør på Ludvigsen","Bakklandet bassangforening","Gamle bybro","Kristiansunds nasjonalsang","Gamle, gule plate med Beach Boys","Det sner","Biffala Lindstrøm","Spæll på fiolin","Feskhandler Thorske","På biltur med Biffala","Hallo hallo","Grønn papegøye på en snor","Jeg kjenner ikke mange jenter","Fiskepudding! Lakrisbåter!","Jeg er en forhekset prinsesse","Trikken hjem","Ingenting så spennende som det","Hurra for fødselsdagsbarnet","Dum og deilig","God morgen Norge","Ku i tunellen","Brilleslange","Dinosauren og månen","spøkelsestoget","Eg ve te Bergen","Kanskje kommer kongen","Nesehornvise","Nesevise","Knutsen og Ludvigsen"];
              
              // #17
              cats ["Domkirker i Norden"] = ["Kristiansand","Stavanger","Bergen","Tønsberg","Oslo","Fredrikstad","Hamar","Molde","Nidaros","Bodø","Tromsø","Ribe","Roskilde","Aarhus","Haderselv","Helsingør","København","Maribo","Odense","Viborg","Aalborg","Gøteborg","Harnosand","Kalmar","Karlstad","Linkoping","Luleå","Lund","Meriestad","Skara","Storkyrkan","Strangnas","Uppsala","Visby","Vasterås","Vaxjo","Helsingfors","Helsinki","Espoo","Kuopio","Oulu","Savonlinna","Tempere","Turku","Reykjavik"];
              
              // #18. 
              cats ["Toppturer på Senja"] = ["Skattvikfjellet","Rubbestadfjellet","Eidefjellet","Sjursviktindan","Steinskarfjellet","Kvænan","Strytinden","Stortinden","Førstefjellet","Andrefjellet","Tredjefjellet","Middagstinden","Saufjellet","Tolan","Sukkertoppen","Husfjellet","Storbrusen","Roalden","Storfjellet","Breitinden","Barden","Segla","Hesten","Keipen","Grytetippen","Kylet","Skinnkollen","Skarelvfjellet","Blåheia","Bukken","Skultran","Kongan","Vardfjellet","Istindan","Mikkelfjellet","Bratthaugen","Svanfjellet","Tverrfjellet","Kolkjerka","Salberget","Årbergnakken","Grinda","Luten","Bunkeskjulet","Fagervikkollen"];
              
              // #19.  
              cats ["Superhelter"] = ["Spider-Man","Iron Man","Captain America","Thor","Hulk","Blacl Widow","Black Panther","Wolverine","Silver Sirfer","Ant-Man","Deadpool","Blade","Ghost Rider","Doctor Strange","Scarlet Witch","Professor X","Wasp","Captain Marvel","Jean Grey","Storm","Beast","Gambit","Colossus","Jessica Jones","Shang-Chi","Gamora","Groot","Supermann","Batman","Wonder Woman","The Flash","Aquaman","Cyborg","Green Lantern","Robin","Batgirl","Supergirl","Nightwing","Hawkeye","Black Lightning","Beast Boy","Lynvingen","Stålmannen","Lynet","Edderkoppen"];
              
              // #20.  
              cats ["Europeiske hovedstader"] = ["Amsterdam","Andorra la Vella","Ankara","Athen","Beograd","Berlin","Bern","Bratislava","Brussel","Budapest","Bucuresti","Chisinau","Dublin","Kyiv","Lisboa","Ljubljana","Luxemburg","Madrid","Minx","Monaco","Moskva","Paris","Podgorica","Praha","Prishtina","Riga","Roma","San Marino","Sarajevo","Skopje","Sofia","Tallinn","Tirana","Vaduz","Valetta","Vilnius","Warszawa","Wien","Zagrep","Nikosia","Vatikanstaten","Nord-Nikosia","Nuuk","Torshavn","London"];
              
              // #21.  
              cats ["Bussholdeplasser i Kristiansand"] = ["Kristiansand rutebilstasjon","Henrik Wergelands gate","Lund torv","Rådhuset","Tollbodgata","Gyldengården","Tinghuset","Kristian ivs gate","Banehaven","Bellevue","Lund kirke","Kvadraturen videregående skole","Hannevika","Galgeberg","Kolsdalen","Trekanten","Idda","Fylkeshuset","Jørgen Moen gate","Stadion","Lumberkrysset","Vågsbygd ringvei nedre","Grimsbrua","Bertesbukta","Grim skole","Andøytoppen","Marvikskrysset","Grimtunet","Bredalsholmen bru","Ternevik","Møvig skole","Andøya industripark","Spinneren","Kroodden","Voieåsen","Auglandsbukta","Dvergsnesveien 170","Barstølveien nedre","Timeneskrysset","Sørlandssenteret vest","Håneskrysset E18","Hamrevann","Bjørndalssletta","Astrids vei","Sykehuset"];
              
              // #22.  
             cats ["Norske TV-programmer"] = ["Skam","Lykkeland","Pørni","LIS","Norsmen","4-stjernes middag","71 grader nord","113","Alle mot alle","Allsang på grensen","Beat for beat","Brennpunkt","Barne-TV","Charterfeber","Dagsrevyen","Debatten","Der ingen skulle tru at nokon kunne bo","Dyrepasserne","Eides sproksjov","Eventyrlig oppussing","Fantorangen","Farmen","Forræder","Førstegangstjenesten","Huskestue","Hver gang vi møtes","Idol","Ikke lov å le på hytta","Jakten på kjærligheten","Kompani Lauritzen","Kongen befaler","Kvelden før kvelden","Luksusfellen","Maskorama","Med Monsen på villspor","Mesternes mester","Paradise hotel","Parterapi","Side om Side","Skal vi danse","Tore på sporet","Vikingane","Vikinger vs nazister","Åndenes makt","Urix"];
             
              // #23.  
              cats ["Ting som flyr"] = ["Hauk","Due","Ugle","Kolibri","Kråke","Ravn","Spurv","Trane","Ørn","Måke","Gås","Flamingo","Falk","And","Sommerfugl","Døgnflue","Blinding","Bie","Veps","Øyenstikker","Knott","Klegg","Marihøne","Mygg","Gresshopper","Humle","Møll","Flaggermus","Flygeekorn","Flygefisk","Pterodactyl","Fly","Helikopter","Varmluftsballong","Fossekall","Rakett","Blimp","Luftskip","Havfly","Paraglider","Drage","Papirfly","Løvetannfrø","Heliumballon","Satelitt"];
              
              // #24
              cats ["Tettsteder i Agder"] = ["Risør","Moen","Arendal","Grimstad","Tvedestrand","Nesgrenda","Kilsund","Rykene","Lillesand","Høvåg","Birkeland","Åmli","Evje","Byglandsfjord","Hovden","Bykle","Gjerstad","Eikeland","Myra","Skålevik","Tveit","Korsvik","Mandal","Krossen","Fårestad","Farsund","Vanse","Vestbygda","Flekkefjord","Sira","Skarpengland","Vennesla","Slettebrotane","Hægebostad","Volleberg","Nodeland-Brennåsen","Søgne","Øyslebø","Høllen","Vigeland","Svennevik","Lyngdal","Skomrak","Feda","Tonstad"];
              
              // #25.   
              cats ["Måner"] = ["Månen","Phobos","Deimos","Ganymede","Callisto","Europa","Titan","Io","Triton","Titania","Rhea","Oberon","Ispetus","Charon","Unbriel","Ariel","Dione","Tethys","Miranda","Mimas","Proteus","Nereid","Hyperion","Phoebe","Larissa","Janus","Galatea","Puck","Himalia","Portia","Juliet","Prometheus","Belinda","Thalassa","Uranus XXVIII","Jupiter LI","Jupiter LII","Jupiter LIV","Jupiter LXXIII","S/2021 N 1","S/2002 N 5","S/2016 J 1","Romulus","Tethys Saturn III","Pandora"];
              
              // #26.  
              cats ["Norske turistattraksjoner"] = ["Operahuset","Vigelandsparken","Akershus festning","Holmenkollen","Det kongelige slott","Tusenfryd","Gamlebyen i Fredrikstad","Verdens ende","Telemarkskanalen","Gaustatoppen","Heddal stavkirke","Hadeland Glassverk","Galdhøpiggen","Rondane nasjonalpark","Dyreparken","Lindesnes fyr","Under","Setesdalbanen","Preikestolen","Kjeragbolten","Flor og Fjære","Bryggen i Bergen","Fløibanen","Trollhaugen","Trolltunga","Folgefonna","Flåmsbanen","Nærøyfjorden","Borgund stavkirke","Vestkapp","Jugendbyen Ålesund","Posebyen","Atlanterhavsparken","Geirangerfjorden","Trollstigen","Atlanterhavsveien","Nidarosdomen","Bergstaden Røros","Torghatten","De syv søstre","Saltstraumen","Reinebringen","Hvalsafari i Andenes","Nordkapp","Langedrag nasjonalpark"];
              
              // #27.  
              cats ["Naturfenomen"] = ["Underkjølt regn","Tåke","Tornado","Ildvirvel","Orkan","Lyn","Torden","Kulelyn","Snøfokk","Perlemorskyer","Kuldebørge","Tørke","Regnbue","Dobbel regnbue","Halo rundt sola","Luftspeiling","Lysende nattskyer","Nordlys","Solformørkelse","Måneformørkelse","Midnattssol","Polarnatt","Stjerneskudd","Meteorsverm","Komet","Solstorm","Blå måne","Planetkonjunksjon","Jordskjelv","Vulkanutbrudd","Geysir","Jordskred","Jettegryte","Stalakitter","Permafrost","Kontinentaldrift","Tidevann","Malstrøm","Hagl","Morild","Trekkfuglenes migrasjon","Monarksommerfuglenes vandring","Korallgyting","Ørkenblomstring","Knølhvalens migrasjon"];
              
              // #28.  
              cats ["Grønne malingsfarger fra Jotun"] = ["Sea spray","Tender green","Jade","Evening green","Shallow water","Lake green","Leaf touch","Forest","Soft mint","Airy green","Porsgrønn","Grønn vier","Stocholmsgrønn","Soft sage","Subtle green","Dewy Moss","Laurbær","Evergreen","Sjøsmaragd","Wild Ivy","Tree leaf","Pale moss","Greenish ocean","Gemstone","Almost spring","Army boots","Pistachio","Avocado green","Leaves","Aprilgrønn","Lime squeeze","Green tea","Urtehage","Kamuflasje","Timian","Lys lime","Vårløv","Juicy green","Grønn papaya","Oliventre","Lime zest","Basil","Avocado","Rain forest","Secret Garden"];
              
              // #29
              cats ["Ordtak"] = ["Morgenstund har gull i mund","Øvelse gjør mester","Den som intet våger, intet vinner","Mange bekker små gjør en stor å","Den som venter på noe godt venter ikke forgjeves","Når enden er god er allting godt","Man må smi mens jernet er varmt","Gammel vaner er vond å vende","Brent barn skyr ilden","Det er bedre med en fugl i hånden enn to på taket","Man skal ikke selge skinner før bjørnen er skutt","Man høster det man sår","Alt til sin tid","Der det er hjerterom er det husrom","Eplet faller ikke langt fra stammen","Like barn leker best","En god venn er gull verdt","Uten mat og drikke duger helten ikke","Borte bra men hjemme best","Kjært barn har mange navn","Når katten er borte danser musene på bordet","Man er sin egen lykkes smed","Penger vokser ikke på trær","Nød lærer naken kvinne å spinne","Sult er den beste kokk","Ulv i fåreklær","En svale gjør ingen sommer","Man skal ikke skue hunden på hårene","Det finnes ikke dårlig klær, bare dårlig klær","Det er lettere sagt enn gjort","Jo flere kokker, jo mere søl","Selv en blind høne kan finne korn","Hovmod står for fall","Tiden leger alle sår","Alle gode ting er tre","Alle veier fører til Rom","Bak skyene er himmelen alltid blå","Bedre føre var enn etter snar","Bedre med trøtte armer enn tomme tarmer","En krone spart er en krone tjent","det er ikke dødens pølse","Bare bok gjør ingen klok","Ut på tur aldri sur","Det en selv baker, er det som best smaker","Midt i smørøyet"];
              
              // #30. 
              cats ["Epler"] = ["Aroma","Rød aroma","Summerred","Rubinstep","Fryd","Eden","Carroll","Quinte","Idunn","Gravenstein","Rød gravenstein","Åkerø","Filippa","Ingrid Marie","James Grieve","Pink Lady","Granny smith","Ambrosia","Cox orange","Gul Richard","Håkons","Leiknes","Kaupanger","Granat","Rosenstrips","Oranie","Rød astrakon","Pederstrup","Maglemer","Dronning Louise","Royal gala","Golden delicious","Red delicious","Fuji","Honeycrisp","Jonagold","Elstar","Evelina","Idared","Cripps red","Pinova","Gule","Grønne","Røde","Rød Ingrid Marie"];
              
              // #31.  
              cats ["Tilberednig av poteter"] = ["Fløtegratinerte","Bakt","Hasselback","Mos","Båter","Røsti","Patatas bravas","Suppe","Salat","Spansk omelett","Raspeballer","Komper","Kompetter","Gull","Gnocchi","Kroketter","Pytt i panne","Lompe","Lefse","Pommes Anna","Pommes frites","Saltbakte","Pommes soufflees","Kokte","Stekte","Colcannon","Champ","Latkes","Tartiflette","Aligot","Truffade","Sheperds pie","Akevitt","Aloo gobi","Batata vada","Dum aloo","Home fries","poutine","Loaded fries","Tater tots","Curly fries","Kroppkaka","Smørstekte","Gratinerte","Poteto Sarada"];
              
              // #32.  
              cats ["Utdødde arter"] = ["Mammut","Sabeltanntiger","Tasmansk pungulv","Irsk kjempehjort","Ullhåret nesehorn","Hulebjørn","Huleløve","Karibisk munkesel","Kortfjesbjørn","Tasmansk emu","Japansk sjøløve","Falklandsulv","Kjempedovendyr","Kjempebever","Dodo","Geirfugl","Vandredue","Karolinaparakitt","Terrorfugl","Latterugle","Labradorand","Pintaskilpadde","Gullpadde","Sørlig magerugefrosk","Megalodon","Kinesisk sverdfisk","Rocky mountain gresshoppe","Titanoboa","Tyrannosaurus rex","Triceraptor","Velicoraptor","Stegosaurus","Brachiosaurus","Diplodocus","Allosaurus","Spinosaurus","Iguanodon","Carnotaurus","Argentinosaurus","Giganotosaurus","Pachycephalosaurus","Oviraptor","Protoceratops","Styracosaurus","Edmontosaurus"];

              // #33.  
              cats ["Brettspill"] = ["Hnefatafel","Dam","Kinasjakk","Ludo","Battelship","Othello","Rummikub","Settlers of cathan","Carcasonne","Puerto Rico","Gnav","Stjerneludo","Monopol","Scrabble","Den forsvunne diamanten","Stigespill","Tre på rad","Fire på rad","Geni","Stratego","Cluedo","Royal Ludo","Sorry!","Spillet om Ole Brum og vennene hans i Hundremeterskogen","Mummispillet","Hint","Ticket to ride","Skippern på spinatjakt","Backgammon","Mastermind","Bezzerwisser","Hitster","Trivial pursuit","Risk","Villkatten","Politisk ukorrekt","Secret Hitler","Alias","Ryktet går","Hues and cues","Codenames","Scotland yard","Kokkelimonke","Just one","Mølle"];
              
              // #34.  
              cats ["Vann og avløp"] = ["Fremmedvann","Overvann","Gråvann","Spillvann","Drikkevann","Hovedvannsledning","Lekkasjevann","Avløpsrør","Spillvannsledning","Bunnledning","Stikkledning","Innløpsdykker","Samleledning","Pumpeledning","Trykkavløp","Dreneringsrør","Nedløp","Sandfang","Sluk","Kum","Overløp","Septiktank","Pumpekum","Slamavskiller","Oljeutskiller","Rør-i-rør","Rørfornying","Punktreparasjon","Grøftefri rehabilitering","Rørspyling","Stakefjær","Kamerainspeksjon","Tetthetsprøving","Lekkasjesøk","Svank","Motfall","Rotinntrengning","Utsig","Tilkbakeslag","Renseanlegg","Pumpestasjon","Overvannsnett","SCADA","VA-norm","NS-EN 13508"];
              
              // #35.  
              cats ["Instrumenter"] = ["Termometer","Vater","Speedometer","Barometer","Geigerteller","Stetoskop","Skalpell","Kompass","Gyrokompass","Sekstant","Altimeter","Sonar","Teleskop","Kikert","Spektometer","Fiolin","Bratsj","Hardingfele","Nøkkelharpe","Gitar","Ukulele","Banjo","Mandolin","Harpe","Lutt","Sitar","Langeleik","Kontrabass","Tverrfløyte","Bukkehorn","Klarinett","Saksofon","Obo","Lur","Munnspill","Trekkspill","Torader","Skarptromme","Bongo","Xylofon","Triangel","Sekkepipe","Trompet","Trombone","Tuba"];
              
              // #36.  
              cats ["Engelske ord med norrønt opphav"] = ["Leg","Skinn","Skull","Freckle","Scar","Husband","Guest","Crawl","Gasp","Window","Knife","Bag","Cake","Egg","Skirt","Rug","Seat","Steak","Loft","Gate","Scale","Sky","Fog","Dirt","Root","Bark","Creek","Bank","Cliff","Reindeer","Bull","Wing","Walrus","Take","Give","Get","Die","Scare","Cut","Lift","Glitter","Rotten","Anger","Loose","Flat"];
              
              // #37.  
              cats ["Japanske ord som brukes i vesten"] = ["Hentai","Ramen","Tofu","Umami","Wasabi","Teriyaki","Sake","Matcha","Panko","Edamame","Sashimi","Miso","Tempura","Gyoza","Mochi","Udon","Bento","Nori","Kombutcha","Shiitake","Karate","Judo","Aikido","Sumo","Kendo","Samurai","Shibari","Katana","Dojo","Sensei","Kamikaze","Ronin","Manga","Anime","Karaoke","Emoji","Origami","Soduko","Bonsai","Haiku","Tamagotchi","Kimono","Yakuza","Seppuku","Tsunami"];
              
              // #38.
              cats ["Asiatiske oppfinnelser"] = ["Papir","Kompasset","Krutt","Blokktrykk","Papirpenger","Seismografen","Trillebåren","Stigbøylen","Bortre","Støpejern","Mekanisk klokke","Vindmølle med horisontal aksel","Hengebroer med jernkjede","QR-koden","Emojier","Hurtigtog","Elektriskriskoker","Walman","Blu-ray","Selfiestang","MP3 spiller","USB minnepinne","Kapselhotell","Spisepinner","Instant-nudler","Rørsukker","Tallet null","Serikultur","Terassejordbruk","Akupunktur","Tannbørste med bust","Toalettpapir","Silke","Porselen","Batikk","Paraplyen","Sammenleggarbar vifte","Knapper","Sjampo","Sjakk","Go","Domino","Yoga","Risdyrkning","Skyggeteater"];
              
              // #39.
              cats ["Øl"] = ["Ringenes pilsner","Frydenlund","Bokk","Vørter","Guiness","Kronenbourg","Hansa fatøl","Mango ipa","Corona","CB","Snøfnugg","Heineken","1664","Tuborg grønn","Aass pilsner","Peroni","Budweiser budvar","Isbjørn","Seidel pils","Stella artoris","Brooklyn lager","Schous","Bavaria ultra","Norrlands Ljus","Hansa spesial","Lucky Jack","Nøgne Ø blonde","Norrlands Djup","Bibelbelte","Bølgetoppen","Augnestyngjen","Erdinger hefe","Staropramen","Lille lørdag","Chang cold brew","Vienna lager","Kinn murar","Humlesus citra","Faith hazy pale","Perler for svin","Wongraven","Ægir Vetlebror","Håkon","San Miguel","Alkoholfri"];
              
              // #40.
              cats ["Ting som bruker batterier"] = ["Fjernkontrollen til TV-en","Veggklokke","Vekkerklokke","Røykvarsler","Kjøkkenvekt","Baderomsvekt","Digitalt steketermometer","Digital dørlås","Trådløs ringeklokke","LED-telys","Elektrisk fluesmekker","Trådløs termostat","Elektrisk tannbørste","Barbermaskin","Nesehårstrimmer","Febertermometer","Høreapparat","Massasjepistol","Elektrisk neglefil","Mobiltelefon","Nettbrett","Bærbar PC","Smartklokke","Armbåndsur","Trådløs datamus","Kalkulator","Bærbar Bluetooth høytaler","Powerbank","Etikettmaskin","WalkieTalkie","Nintendo switch","Radiostyrt bil","Drone","VR briller","Snakkende dukke","Elektrisk togsett","Drill","Sirkelsag","Lommelykt","Hodelykt","Elbil","Elsykkel","Elsparkesykkel","Robotgressklipper","Viltkamera"];
              
              // #41.
              cats ["Konspirasjonsteorier"] = ["CIA drepte Kennedy","FBI stod bak 9/11","Månelandingen skjedde ikke","Prinsesse Diana ble drept av britisk etterretning","Kondensstripene fra fly inneholder farlige kjemikalier","Vaksiner fører til autisme","Holocaust skjedde ikke","Obama er ikke født i USA","En hemmelig orden styrer verdensøkonomien","Frimurerlosjen er en hemmelig orden som kontrollerer rettsvesen og politikk","Satanistiske pedofiler styrer verden og motarbeides av Trump","Europeiske politikere samarbeider med arabiske land for å islamisere Europa","Den hvite befolkningen byttes ut med ikke vestlige innvandrere","Verdensledere møtes i en skog i California for å utføre okkulte ritualer","Amerikanske myndigheter har bygger konsentrasjonsleirer for sin egen befolkning","Denver Airport er hovedkvarter for Illuminati","President Roosevelt visste om angrepet på Pearl Harbour på forhånd","FNs bærekraftmål er en plan for å innføre et globalt diktatur","Hitler begikk ikke selvmord","Titanic sank ikke","Britiske myndigheter lot skipet Lusitania bli senket av tyskerne for å få USA med i første verdenskrig","M/S Estonia sank pga våpensmugling","Middelalderen mellom 614 og 911 skjedde aldri","Sivilisasjonen Tartaria ble utslettet fra historiebøkene på 1800-tallet","Jesus blodlinje overlevde gjennom Maria Magdalena","Et romskip krasjet i New Mezico i 1947","Jorden er en flat skive","Jorden er hul","Et amerikansk forskninganlegg i Alaska brukes for å skape naturkatastrofer","5G brukes til tankekontroll","Area 51","En planet er på kollisjonskurs med jorden","Det finnes en bil som går på rent vann","Fossiler er plantet av forskere","Fugler er ikke ekte","Simuleringsteorien","Mikrobrikker i vaksiner","Fluor i drikkevannet senker IQ-en","Elvis Presley Iscenesatte sin egen død","Kloning av kjendiser","Lizard people","Men in black","Finland finnes ikke","Australia eksisterer ikke","Keanu Reeves er udødelig"];
              
              // #42.
              cats ["Verdens lengste"] = ["Meet the press","Canadas kystlinje","Nilen","Flyturen mellom New York of Singapor","Quamdo Bangda rullebane","Lærdalstunellen","Danyang-Kunshang broen","Gotthard-basetunell","Seikantunellen","Nettpyton","Den panamerikanske hovedveien","Highway 1","Khmer-alfabetet","Taumatawhakatangipangakoauauotamateaturipukakapikimaungahoronukuhokaiwhenuakitanatahu","Sultan Kosen","Hans Langseth sitt skjegg","Andesfjellene","Mammoth cave","Den kinesiske mur","Blåhval","Yarlung tsangpo grand canyon","Great Barrier Reef","Praia do cassino","Scoresbysundet","Den arabiske halvøy","Lake tanganyika","Suez kanalen","Grensa mellom USA og Canada","Malakkstredet","Highway 10","Den transibirske jernbanen","Druzhba-rørledingen","Kjempeslimorm","Aferikansk elefant","Hvalhai","Rød brennmanet","Albatross","Seawise giant","Icon of the seas","Steel dragon 2000","In Search of Lost Time","Louis XIV","Prora","Logistics (2012)","Mahabharata"];
              
                          
              // #43. 
              cats ["Spiselige vekster fra Amerika"] = ["Hageblåbær","Potet","Søtpotet","Tomat","Paprika","Chili","Gresskar","Flaskegresskar","Spagettigresskar","Squash","Mais","Kidneybønner","Limabønner","Jordskokk","Kassava","Avokado","Svarte bønner","Pintobønner","Peanøtter","Quinoa","Amarant","Chia","Villris","Solsikkefrø","Kakaobønner","Vanilje","Ananas","Papaya","Pasjonsfrukt","Dragefrukt","Kaktusfiken","Jordbær","Tranebær","Aroniabær","Cashewnøtter","Paranøtter","Pekannøtter","Jalapeno","Habanero","Cayenne","Stevia","Guava","Pawpaw","Tamrillo","Physalis"];
              
                          
              // #44.
              cats ["Spiselige vekster fra Eurasia"] = ["Gulerot","Pastinakk","Persillerot","Sellerirot","Rødbete","Kålrot","Nepe","Reddiker","Pepperrot","Hodekål","Brokkoli","Blomkål","Kinakål","Spisskål","Gul løk","Rødløk","Hvitløk","Spinat","Hodesalat","Asparges","Artisjokk","Fennikel","Agurk","Rabarbra","Eple","Pære","Plomme","Fersken","Nektarin","Granateple","Oliven","Sitron","Banan","Mango","Kiwi","Honningmelon","Rips","Erter","Pinjekjerner","Linser","Soyabønner","Hvete","Bygg","Mandel","Hasselnøtt"];
              
              // #45.
              cats ["Hummer og kanari"] = ["Hinder","Brygge","Prater","Nøkkel","Morgen","Kaster","Handel","Riktig","Middag","Boller","Ekstra","Herlig","Hjerte","Onsdag","Blyant","Puster","Gutter","Smiler","Selger","Politi","Himmel","Voksen","Tidlig","Arbeid","Skogen","Følger","Farger","Mykhet","Sokker","Datter","Søndag","Hjelpe","Kirker","Erfare","Tittel","Musikk","Brille","Linjer","Sirkel","Design","Snakke","Genser","Soldat","Jorden","Sedler"];
       
            // Functions
            
            function deselect() {
              if (selected != 0) {
                selected.style = "";
                selected = 0;
                document.getElementById("deselect").disabled = true;
              }
            }
            
            function stringToLightColor(str) {
              let hash = 0;
              for (let i = 0; i < str.length; i++) {
                hash = str.charCodeAt(i) + ((hash << 5) - hash);
              }

              const h = Math.abs(hash) % 360;
              const s = 70;
              const l = 80 + (Math.abs(hash) % 10); 

              const lDev = l / 100;
              const a = (s * Math.min(lDev, 1 - lDev)) / 100;
  
              const f = (n) => {
                const k = (n + h / 30) % 12;
                const color = lDev - a * Math.max(Math.min(k - 3, 9 - k, 1), -1);
                return Math.round(255 * color).toString(16).padStart(2, "0");
              };

              return `#${f(0)}${f(8)}${f(4)}`;
            }
            
            function getRandomHexColor() {
              return '#' + Math.floor(Math.random() * 16777215).toString(16);
            }
            
            function finishCategory(b) {
              b.innerHTML  =  '<b>' + b.category + '</b>';
              b.disabled = true;
              b.style.background= stringToLightColor(b.category);
            }
            
            function checkCategories() {
              const wordDict = new Map();
              // Check that each category has 45 entries.
              for (const [key, value] of Object.entries(cats)) {
                if (value.length < 45) {
                  alert(`Entry for ${key} has length ${value.length}`);
                }
                for (let i = 0; i < 45; i++) {
                  wordlist.push([value[i], key]);
                  if (wordDict.has(value[i])) {
                      alert(`Duplicate word ${value[i]}`);
                  }
                  else {
                      wordDict.set(value[i], true);
                  }
                }
              }
            }
            
            function shuffleArray(array) {
              for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
              }
            }
            
            function saveState() {
                localStorage.clear();
                
                localStorage.setItem('score', score + '');
                localStorage.setItem('mistakes', mistakes + '');
                
                var t = document.getElementById('the_table');
                for (let i = 0; i < t.rows.length; i++) {
                  let row = t.rows[i];
                  for (let j = 0; j < row.cells.length; j++) {
                    let cell = row.cells[j];
                    let button = cell.firstChild;
                    localStorage.setItem(`${i}_${j}_category`, button.category);
                    localStorage.setItem(`${i}_${j}_cluster`, JSON.stringify(button.cluster));
                    localStorage.setItem(`${i}_${j}_innerHTML`, button.innerHTML);
                    localStorage.setItem(`${i}_${j}_title`, button.title);
                  }
                }
                
            }
            
            function putWordsInBoard() {
              shuffleArray(wordlist);
              var currentWordIndex = 0;
              var table = document.getElementById("the_table");
              for (let i = 0, row; row = table.rows[i]; i++) {
                for (let j = 0, col; col = row.cells[j]; j++) {
                  var button = col.firstElementChild;
                  // button.pos = currentWordIndex;
                  button.textContent = wordlist[currentWordIndex][0];
                  button.category = wordlist[currentWordIndex][1];
                  button.cluster = [button.textContent];
                  currentWordIndex += 1;
                }
              }
            }
            
            function startFireworks() {
              const canvas = document.getElementById('fireworks');
              const ctx = canvas.getContext('2d');
              let w, h;
              let particles = [];
              let fireworks = [];

              function resize() {
                w = canvas.width = window.innerWidth;
                h = canvas.height = window.innerHeight;
              }
              window.addEventListener('resize', resize);
              resize();

              class Firework {
                constructor() {
                    this.x = Math.random() * w;
                    this.y = h;
                    this.tx = Math.random() * w;
                    this.ty = Math.random() * (h / 2);
                    this.color = `hsl(${Math.random() * 360}, 100%, 50%)`;
                    this.speed = 2 + Math.random() * 2;
                    this.angle = Math.atan2(this.ty - this.y, this.tx - this.x);
                    this.vx = Math.cos(this.angle) * this.speed;
                    this.vy = Math.sin(this.angle) * this.speed;
                    this.exploded = false;
                }

                update() {
                    this.x += this.vx;
                    this.y += this.vy;
                    if (this.vy < 0 && this.y < this.ty) {
                        this.explode();
                    } else if (this.vy > 0 && this.y > this.ty) { // Should technically not happen with simple upward movement
                         this.explode();
                    }
                }

                explode() {
                    this.exploded = true;
                    for (let i = 0; i < 50; i++) {
                        particles.push(new Particle(this.x, this.y, this.color));
                    }
                }

                draw() {
                    ctx.beginPath();
                    ctx.arc(this.x, this.y, 3, 0, Math.PI * 2);
                    ctx.fillStyle = this.color;
                    ctx.fill();
                }
              }

              class Particle {
                constructor(x, y, color) {
                    this.x = x;
                    this.y = y;
                    this.color = color;
                    const angle = Math.random() * Math.PI * 2;
                    const speed = Math.random() * 3;
                    this.vx = Math.cos(angle) * speed;
                    this.vy = Math.sin(angle) * speed;
                    this.alpha = 1;
                    this.decay = Math.random() * 0.015 + 0.005;
                }

                update() {
                    this.x += this.vx;
                    this.y += this.vy;
                    this.vy += 0.05; // gravity
                    this.alpha -= this.decay;
                }

                draw() {
                    ctx.save();
                    ctx.globalAlpha = this.alpha;
                    ctx.beginPath();
                    ctx.arc(this.x, this.y, 2, 0, Math.PI * 2);
                    ctx.fillStyle = this.color;
                    ctx.fill();
                    ctx.restore();
                }
              }

              function loop() {
                // Clear with a trail effect
                ctx.globalCompositeOperation = 'destination-out';
                ctx.fillStyle = 'rgba(0, 0, 0, 0.1)'; 
                ctx.fillRect(0, 0, w, h);
                ctx.globalCompositeOperation = 'lighter';

                // Launch new firework randomly
                if (Math.random() < 0.05) {
                    fireworks.push(new Firework());
                }

                // Update and draw fireworks
                for (let i = fireworks.length - 1; i >= 0; i--) {
                    fireworks[i].update();
                    fireworks[i].draw();
                    if (fireworks[i].exploded) {
                        fireworks.splice(i, 1);
                    }
                }

                // Update and draw particles
                for (let i = particles.length - 1; i >= 0; i--) {
                    particles[i].update();
                    particles[i].draw();
                    if (particles[i].alpha <= 0) {
                        particles.splice(i, 1);
                    }
                }

                requestAnimationFrame(loop);
              }

              loop();
            }
            
            function setUpBoard() {
              // Just sets up the dom elements; does not put words in them.
              var b = document.getElementById("board");   
              const table = document.createElement('table');
              table.id = 'the_table';
              for (let i = 0; i < M; i++) {
                const tr = document.createElement('tr');
                tr.classList.add('.row');
                for (let j = 0; j < M; j++) {
                   const td = document.createElement('td');
                   td.class = "bigbut";
                   const button = document.createElement('button');
                   button.class = "bigbut"
                   button.onclick = function() {
                       if (selected == button) {
                         deselect();
                         return;
                       }
                       button.style = "filter: invert(100%)";
                       
                       if (selected == 0) {
                           selected = button;
                           document.getElementById("deselect").disabled = false;
                           return;
                       }
                       
                       document.getElementById("deselect").disabled = true;

                       if (button.category == selected.category) {
                         
                         firstbut = button;
                         secondbut = selected;
                         
                         // Deselect
                         selected.style = "";
                         button.style = "";
                         selected = 0;
                         score = score + 1;
                         
                         // Merge
                         firstbut.cluster = firstbut.cluster.concat(secondbut.cluster);
                         // console.log(firstbut.cluster);
                         if (firstbut.cluster.length == 2) {
                           firstbut.innerHTML = '<b>' + firstbut.cluster.join('; ') + '</b>';
                         } else {
                           firstbut.innerHTML = '<b>' + firstbut.cluster.slice(0, 2).join(', ') + ', ... <span class="red">[' + firstbut.cluster.length + ']</span></b>';
                           firstbut.title = firstbut.cluster.join('\n');
                         }
                         if (firstbut.cluster.length == 45) {
                             finishCategory(firstbut);
                         }
                         
                         document.getElementById("score").textContent = score;
                         // Remove the button for the eliminated word.
                         secondbut.title = '';
                         // if (currentWordIndex < wordlist.length) {
                         //  secondbut.textContent = wordlist[currentWordIndex][0];
                         //  secondbut.category = wordlist[currentWordIndex][1];
                         // secondbut.cluster = [secondbut.textContent];
                         //  currentWordIndex += 1;
                         // } else {
                             secondbut.textContent = '';
                             secondbut.disabled = true;
                             
                             // Remove not just the button but the entire <td>.
                             secondbut.parentElement.remove();
                        // }
                         
                       } else {
                         mistakes = mistakes + 1;
                         document.getElementById("mistakes").textContent = mistakes;
                         // Shake it
                         button.classList.add('shake');
                         selected.classList.add('shake');
                         
                         button.addEventListener('animationend', () => {
                           button.classList.remove('shake');
                           button.style = "";
                         }, { once: true });
  
                         old_selected = selected;
                         old_selected.addEventListener('animationend', () => {
                           old_selected.classList.remove('shake');
                           old_selected.style = "";
                         }, { once: true });
  
                         selected = 0;
                       }
                       saveState();
                       if (score == 1980) {
                           window.alert("You win!!");
                           startFireworks();
                       }
                   };
                   td.appendChild(button);
                   tr.appendChild(td);
                }
                table.appendChild(tr);
              }
              
              document.getElementById("board").appendChild(table);
            }
            
            function loadState() {
                s = localStorage.getItem('score');
                if (s == null) {
                    putWordsInBoard();
                    return;
                }
                score = Number(s);
                document.getElementById("score").textContent = score;
                
                s = localStorage.getItem('mistakes');
                if (s == null) {
                    putWordsInBoard();
                    return;
                }
                mistakes = Number(s);
                document.getElementById("mistakes").textContent = mistakes;
                
                var currentWordIndex = 0;
                var table = document.getElementById("the_table");
                var cells_to_remove = [];
                for (let i = 0, row; row = table.rows[i]; i++) {
                  for (let j = 0, col; col = row.cells[j]; j++) {
                    var button = col.firstElementChild;
                    // button.pos = currentWordIndex;
                    button.category = localStorage.getItem(`${i}_${j}_category`);
                    button.cluster = JSON.parse(localStorage.getItem(`${i}_${j}_cluster`));
                    if (Array.isArray(button.cluster) && button.cluster.length == 45) {
                        finishCategory(button);
                    }
                    button.innerHTML = localStorage.getItem(`${i}_${j}_innerHTML`);
                    button.title = localStorage.getItem(`${i}_${j}_title`);
                    currentWordIndex += 1;
                    if (button.innerHTML == '') {
                        // No word here, remove the whole <td>
                        cells_to_remove.push(col);
                    }
                  }
                }
                for (let i = 0; i < cells_to_remove.length; i++) {
                    cells_to_remove[i].remove();
                }
            }
            
            checkCategories();
            setUpBoard();
            loadState();
        </script>

</html>
