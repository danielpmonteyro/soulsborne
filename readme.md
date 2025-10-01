# Soulsborne Database (JSON)

This repository provides a structured **JSON database** containing information from the Soulsborne games (FromSoftware).
The main focus at the moment is on **bosses**, with detailed data such as lore, stats, attacks, resistances, rewards, and strategies.

The goal of this project is to give developers, students, and hobbyists a practical dataset to learn from and experiment with. The most important thing is that you have fun while practicing and building with this database.

In the future, the project will expand to include **mobs, weapons, armor, and more content from other FromSoftware titles**.

---

## Purpose

This project is non-commercial and was created to:

* Provide a realistic, structured dataset for developers to practice working with JSON.
* Be a resource for experimenting with APIs, databases, and data manipulation.
* Offer a base for learning how to:

  * Query and filter complex data structures
  * Build APIs (REST/GraphQL)
  * Create data visualizations, dashboards, and interactive wikis
  * Prototype apps or game-related tools

---

## Data Structure

Each boss follows a detailed JSON format.

Example:

```json
{
  "name": "Asylum Demon",
  "location": "Northern Undead Asylum",
  "type": "solo_boss",
  "is_optional": false,
  "is_DLC": false,
  "lore": {
    "title": "The Gatekeeper of Lordran",
    "description": "The Asylum Demon is the first major challenge...",
    "connections": [
      "Created by the Bed of Chaos.",
      "Placed as a filter for the Chosen Undead."
    ]
  },
  "enemies": {
    "Asylum Demon": {
      "hp": {
        "ng": 813,
        "ng_plus": 2195
      },
      "description": "A large, cumbersome demon..."
    }
  },
  "attacks": [
    {
      "name": "Hammer Swing",
      "type": "melee",
      "damage": 190,
      "description": "A wide, horizontal sweep...",
      "recommended_response": "Block or roll to the right."
    }
  ],
  "rewards": {
    "souls": {
      "NG": 2000,
      "NG+": 10000
    },
    "items": [
      {
        "condition": "First encounter only",
        "items": ["Demon's Great Hammer"]
      }
    ]
  }
}
```

The structure is designed to be consistent and easy to use programmatically, while still flexible for expansion.

---

## Project Status

* **Dark Souls I – boss data available**
* **Dark Souls III – boss data completed**
* **Dark Souls II – currently in progress**
* Future: mobs, weapons, armor, and additional content from other FromSoftware titles

---

## Possible Use Cases

* Building public APIs (REST or GraphQL)
* Creating interactive wikis or companion apps
* Practicing front-end development (React, Vue, Angular, etc.)
* Testing databases (SQL and NoSQL) with structured JSON
* Developing tools like calculators, simulators, or dashboards

---

## Contributing

Contributions are welcome. To contribute:

1. Fork the repository.
2. Create a branch (`feature/new-boss`).
3. Add or modify JSON files following the existing structure.
4. Open a Pull Request with a clear description of your contribution.

---

## Disclaimer

This is a **fan-made, non-commercial project**.
All names, characters, locations, and descriptions are property of **FromSoftware** and **Bandai Namco Entertainment**.

The database is provided **for educational and practice purposes only** and must not be used commercially.

---

## License

This project is released under the **MIT License**.
You are free to use, modify, and distribute it, provided that you give proper credit and respect the original copyrights of FromSoftware.

---

## Contact

Email: **[danielpmont55@gmail.com](mailto:danielpmont55@gmail.com)**
Instagram: **[@danielpmonteyro](https://instagram.com/danielpmonteyro)**
