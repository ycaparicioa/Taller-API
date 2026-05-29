Parte 1: REST API (PokeAPI)

1. ¿Qué API elegiste y por qué? Elegí la PokeAPI porque ofrece una estructura de datos jerárquica muy completa que permite practicar parámetros de consulta, navegación entre recursos sin necesidad de autenticación compleja y me gusta mucho.

2. ¿Qué datos devuelve? Devuelve información técnica sobre Pokémon: nombres, tipos, habilidades, estadísticas de combate, movimientos y URLs con imágenes (sprites).

3. ¿Usa token o no? ¿Qué tipo? No utiliza token; es una API de acceso público y gratuito.

4. Códigos de estado recibidos:
   
    GET /pokeapi.co/api/v2/pokemon: 200 OK
    
    GET /pokeapi.co/api/v2/pokemon/pikachu: 200 OK
    
    GET pokeapi.co/api/v2/pokemon?limit=10&offset=20: 200 OK
    
    GET pokeapi.co/api/v2/ability/3/: 200 OK
    
    GET pokeapi.co/api/v2/type/electr: 200 OK
   
6. ¿Qué aprendiste diferente a JSONPlaceholder?

Aprendí que las APIs reales tienen relaciones complejas. Mientras JSONPlaceholder es lineal, en PokeAPI un recurso (Pokémon) te entrega enlaces a otros recursos (Habilidades), lo que obliga a entender mejor la arquitectura de la API.

Mis get 

Get 1:

<img width="1086" height="928" alt="image" src="https://github.com/user-attachments/assets/c2e220c6-5a17-401d-b1ec-6998a63ed7ef" />

Get 2: 

<img width="1095" height="922" alt="image" src="https://github.com/user-attachments/assets/7522fcde-3cc5-4df6-aa8b-d513616b4bb1" />

Get 3:

<img width="1068" height="916" alt="image" src="https://github.com/user-attachments/assets/c203ec80-2556-40d3-8fde-e82ebab2e147" />

Get 4:

<img width="1076" height="919" alt="image" src="https://github.com/user-attachments/assets/8a765a82-56f9-497d-be03-e6ac7048a0a8" />

Get 5: 

<img width="1093" height="910" alt="image" src="https://github.com/user-attachments/assets/f8b79790-a9ed-4c49-ae48-07990f26f387" />

Parte 2: GraphQL (Countries API)

1. ¿Qué diferencia encontraste vs REST?

La principal diferencia es la eficiencia. En REST, si solo quiero el nombre del país, el endpoint me devuelve 50 campos más (over-fetching). En GraphQL, yo pedí únicamente name y capital, reduciendo el tamaño de la respuesta.

<img width="1096" height="845" alt="image" src="https://github.com/user-attachments/assets/d2e74e00-20fd-4797-b476-97dc67374e8c" />


2. ¿Cuántos requests REST necesitarías para reemplazar tu query más compleja? 
Necesitaría 3 requests:

-country/CO para datos básicos.

-languages filtrado por el país para los detalles del idioma.

-continents para traer la información de la región.  

<img width="1083" height="891" alt="image" src="https://github.com/user-attachments/assets/43cac529-900d-4162-9e27-e92e04c9d868" />

<img width="1091" height="916" alt="image" src="https://github.com/user-attachments/assets/f218d8db-2193-4b88-9d41-bd8f77fcaab2" />


3. ¿En qué proyecto real usarías GraphQL?

Lo usaría en una plataforma como Netflix o Spotify, donde un usuario tiene mucha información relacionada (playlists, artistas, géneros, seguidores) y necesito cargar todo de manera eficiente para que la interfaz no sea lenta.

<img width="1081" height="949" alt="image" src="https://github.com/user-attachments/assets/ef35e97e-8a99-457b-9b6b-3a73ffe272a0" />

