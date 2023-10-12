## Data in hygraph zetten

Dit heb ik gedaan met behulp van deze video: [GraphCMS, GraphQL, and Nextjs - Let's Build A Static Site](https://www.youtube.com/watch?v=oUZLx79AN1A)

Nadat ik dat gedaan had was het belangrijk de endpoint en key in de dotenv te zetten.

Ik gebruikte Justus boilerplate om te zien hoe je met graphql de data uit hygraph ophaalt: [Justus boilerplate](https://github.com/ju5tu5/boilerplate-sveltekit-hygraph)

Helaas lukte het daarna nog niet om de data tevoorschijn te halen. Ik kreeg een error dat ik geen permission had. In Hygraph had ik iets nog niet goed staan.

Toen heb ik het volgende gedaan: 

### Ik ging naar de API settings
![image](https://github.com/r20222/we-love-web-app/assets/101579892/00304872-0f13-41ba-b591-c56dfed7b2f0)

### Ik moest bij de token zijn:
![image](https://github.com/r20222/we-love-web-app/assets/101579892/bd9876b0-29ce-4d89-8eb8-191cfdad080e)

### Daarna heb ik permissions toegevoegd voor de content & management API:
![image](https://github.com/r20222/we-love-web-app/assets/101579892/f15205bb-0648-4736-983f-37522b4b3525)
![image](https://github.com/r20222/we-love-web-app/assets/101579892/f02b77eb-b24d-4923-8cf7-20f8f173510c)

