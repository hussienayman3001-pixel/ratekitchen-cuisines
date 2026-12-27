# RateKitchen

RateKitchen is a map of the world where every country is a kitchen and visitors give it a score out of ten. There are 192 kitchens, one page per country, each with its signature plate and a list of dishes from that country. You open a country, rate its food from 1 to 10, and see how the world rates it: a global ranking, a head-to-head comparison, a daily Battle Royale between two countries, and Allies & Rivals for who rates whom harshly.

**Live site: [ratekitchen.vercel.app](https://ratekitchen.vercel.app/)**

Every kitchen starts from an editorial guide score, so no country is empty on day one, and each real vote pulls that score toward what visitors actually think. One account rates a country once and can change its rating; guest votes are allowed but limited per network. Where a country has no votes yet, the site says so and shows the guide score rather than inventing a ranking.

## The 192 kitchens

Each country page is at `https://ratekitchen.vercel.app/country/<code>`. This is the signature plate the site gives each one.

| Country | Signature plate |
| --- | --- |
| Afghanistan | Kabuli pulao |
| Albania | Tavë kosi |
| Algeria | Couscous |
| Andorra | Escudella |
| Angola | Muamba de galinha |
| Argentina | Asado |
| Armenia | Khorovats |
| Australia | Meat pie |
| Austria | Wiener schnitzel |
| Azerbaijan | Plov |
| Bahamas | Cracked conch |
| Bahrain | Machboos |
| Bangladesh | Shorshe ilish |
| Barbados | Cou-cou and flying fish |
| Belarus | Draniki |
| Belgium | Moules-frites |
| Belize | Rice and beans |
| Benin | Amiwo |
| Bhutan | Ema datshi |
| Bolivia | Salteñas |
| Bosnia and Herzegovina | Ćevapi |
| Botswana | Seswaa |
| Brazil | Feijoada |
| Brunei | Ambuyat |
| Bulgaria | Banitsa |
| Burkina Faso | Riz gras |
| Burundi | Boko boko |
| Cabo Verde | Cachupa |
| Cambodia | Fish amok |
| Cameroon | Ndolé |
| Canada | Poutine |
| Central African Republic | Gozo |
| Chad | Boule |
| Chile | Empanada de pino |
| China | Peking duck |
| Colombia | Bandeja paisa |
| Comoros | Langouste à la vanille |
| Congo | Poulet moambé |
| Costa Rica | Gallo pinto |
| Croatia | Peka |
| Cuba | Ropa vieja |
| Cyprus | Souvla |
| Czechia | Svíčková |
| Côte d&#x27;Ivoire | Attiéké |
| DR Congo | Poulet à la moambé |
| Denmark | Smørrebrød |
| Djibouti | Skoudehkaris |
| Dominican Republic | La bandera |
| Ecuador | Encebollado |
| Egypt | Koshari |
| El Salvador | Pupusas |
| Equatorial Guinea | Succotash |
| Eritrea | Zigni |
| Estonia | Rukkileib |
| Eswatini | Sishwala |
| Ethiopia | Doro wat |
| Falkland Islands | Roast lamb |
| Fiji | Kokoda |
| Finland | Karjalanpiirakka |
| France | Coq au vin |
| Gabon | Poulet nyembwe |
| Gambia | Domoda |
| Georgia | Khachapuri |
| Germany | Sauerbraten |
| Ghana | Waakye |
| Greece | Moussaka |
| Greenland | Suaasat |
| Guatemala | Pepián |
| Guinea | Poulet yassa |
| Guinea-Bissau | Caldo de mancarra |
| Guyana | Pepperpot |
| Haiti | Griot |
| Honduras | Baleada |
| Hong Kong | Dim sum |
| Hungary | Gulyás |
| Iceland | Kjötsúpa |
| India | Biryani |
| Indonesia | Nasi goreng |
| Iran | Chelo kabab |
| Iraq | Masgouf |
| Ireland | Irish stew |
| Israel | Falafel |
| Italy | Pizza margherita |
| Jamaica | Ackee and saltfish |
| Japan | Sushi |
| Jordan | Mansaf |
| Kazakhstan | Beshbarmak |
| Kenya | Nyama choma |
| Kosovo | Flija |
| Kuwait | Machboos |
| Kyrgyzstan | Beshbarmak |
| Laos | Larb |
| Latvia | Pelēkie zirņi |
| Lebanon | Kibbeh |
| Lesotho | Papa |
| Liberia | Dumboy |
| Libya | Bazeen |
| Liechtenstein | Käsknöpfle |
| Lithuania | Cepelinai |
| Luxembourg | Judd mat Gaardebounen |
| Macau | Portuguese egg tart |
| Madagascar | Romazava |
| Malawi | Nsima |
| Malaysia | Nasi lemak |
| Maldives | Mas huni |
| Mali | Tiguadege na |
| Malta | Stuffat tal-fenek |
| Mauritania | Thieboudienne |
| Mauritius | Dholl puri |
| Mexico | Tacos al pastor |
| Moldova | Mămăligă |
| Monaco | Barbagiuan |
| Mongolia | Buuz |
| Montenegro | Njeguški pršut |
| Morocco | Tagine |
| Mozambique | Frango peri-peri |
| Myanmar | Mohinga |
| Namibia | Kapana |
| Nepal | Dal bhat |
| Netherlands | Stamppot |
| New Caledonia | Bougna |
| New Zealand | Roast lamb |
| Nicaragua | Gallo pinto |
| Niger | Dambou |
| Nigeria | Jollof rice |
| North Korea | Raengmyeon |
| North Macedonia | Tavče gravče |
| Norway | Fårikål |
| Oman | Shuwa |
| Pakistan | Biryani |
| Palestine | Musakhan |
| Panama | Sancocho |
| Papua New Guinea | Mumu |
| Paraguay | Sopa paraguaya |
| Peru | Ceviche |
| Philippines | Adobo |
| Poland | Pierogi |
| Portugal | Bacalhau à Brás |
| Puerto Rico | Mofongo |
| Qatar | Machboos |
| Romania | Sarmale |
| Russia | Pelmeni |
| Rwanda | Brochettes |
| Samoa | Palusami |
| San Marino | Torta Tre Monti |
| Saudi Arabia | Kabsa |
| Senegal | Thieboudienne |
| Serbia | Ćevapi |
| Seychelles | Grilled fish |
| Sierra Leone | Cassava leaves |
| Singapore | Hainanese chicken rice |
| Slovakia | Bryndzové halušky |
| Slovenia | Potica |
| Solomon Islands | Poi |
| Somalia | Bariis iskukaris |
| South Africa | Bobotie |
| South Korea | Kimchi |
| South Sudan | Asida |
| Spain | Paella |
| Sri Lanka | Rice and curry |
| Sudan | Ful medames |
| Suriname | Pom |
| Sweden | Köttbullar |
| Switzerland | Fondue |
| Syria | Kibbeh |
| São Tomé and Príncipe | Calulu |
| Taiwan | Beef noodle soup |
| Tajikistan | Qurutob |
| Tanzania | Ugali |
| Thailand | Pad thai |
| Timor-Leste | Ikan sabuko |
| Togo | Fufu |
| Tonga | ʻOta ʻika |
| Trinidad and Tobago | Doubles |
| Tunisia | Couscous |
| Turkey | Döner kebab |
| Turkmenistan | Plov |
| Uganda | Matooke |
| Ukraine | Borscht |
| United Arab Emirates | Harees |
| United Kingdom | Fish and chips |
| United States | Hamburger |
| Uruguay | Asado |
| Uzbekistan | Plov |
| Vanuatu | Laplap |
| Vatican City | Fettuccine alla Papalina |
| Venezuela | Pabellón criollo |
| Vietnam | Pho |
| Western Sahara | Couscous |
| Yemen | Saltah |
| Zambia | Nshima |
| Zimbabwe | Sadza |

## Where to start

- All countries in one list: [ratekitchen.vercel.app/countries](https://ratekitchen.vercel.app/countries)
- How the score is worked out: [ratekitchen.vercel.app/about](https://ratekitchen.vercel.app/about)

The site ships in twelve languages, including Arabic, Spanish, French, Portuguese, German, Japanese, Turkish, Italian, Polish, Ukrainian and Chinese.
