## Sample State

`{`
  `entities: {`
    `users: {`
      `7: {`
        `id: 7,`
        `username: "cristiano_ronaldo",`
        `feedIds: [1, 2],`
        `favoriteIds: [2],`
      `},`
      `11: {`
        `id: 11,`
        `username: "paulo_dybala",`
        `feedIds: [3, 4],`
        `favoriteIds: [3],`
      `}`
    `},`
    `feeds: {`
      `1: {`
        `id: 1,`
        `feedName: "Politics",`
        `sourceIds: [2, 3],        `
      `},`
      `4: {`
        `id: 4,`
        `feedName: "Football",`
        `sourceIds: [1, 4],    `
      `}`
    `},`
    `sources: {`
      `2: {`
        `id: 2,`
        `sourceName: "Politico",`
        `articleIds: [5, 8],        `
      `},`
      `4: {`
        `id: 4,`
        `sourceName: "Wembley Twitter",`
        `articleIds: [6, 7],    `
      `}`
    `},`
    `articles: {`
      `5: {`
        `id: 5,`
        `articleName: "What did the President tweet this time?",       `
      `},`
      `7: {`
        `id: 7,`
        `articleName: "Trade rumours erupt as window closes",`
      `}`
    `}`
  `},`
  `ui: {`
    `loading: true/false`
  `},`
  `errors: {`
    `login: ["Incorrect username/password combination"],`
  `},`
  `session: { currentUserId: 7 }`
`}`