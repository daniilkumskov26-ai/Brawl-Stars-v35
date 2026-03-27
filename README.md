#// Simple Brawl Stars-like game (v35 inspired) with Power League system // Run in browser console or Node (basic simulation)

class Brawler { constructor(name, hp, attack) { this.name = name; this.hp = hp; this.maxHp = hp; this.attack = attack; }

hit(target) { const dmg = Math.floor(Math.random() * this.attack) + 5; target.hp -= dmg; console.log(${this.name} hits ${target.name} for ${dmg}); }

isAlive() { return this.hp > 0; } }

class Player { constructor(name) { this.name = name; this.trophies = 0; this.rank = "Bronze"; }

updateRank() { if (this.trophies > 800) this.rank = "Diamond"; else if (this.trophies > 500) this.rank = "Gold"; else if (this.trophies > 200) this.rank = "Silver"; else this.rank = "Bronze"; } }

class Match { static fight(b1, b2) { console.log(\n⚔️ ${b1.name} vs ${b2.name}); while (b1.isAlive() && b2.isAlive()) { b1.hit(b2); if (b2.isAlive()) b2.hit(b1); }

const winner = b1.isAlive() ? b1 : b2;
console.log(`🏆 Winner: ${winner.name}`);
return winner;

} }

class PowerLeague { constructor(player) { this.player = player; }

playMatch() { const enemy = new Brawler("Enemy", 100, 20); const myBrawler = new Brawler("Shelly", 110, 25);

const winner = Match.fight(myBrawler, enemy);

if (winner === myBrawler) {
  this.player.trophies += 50;
  console.log("+50 trophies");
} else {
  this.player.trophies -= 25;
  console.log("-25 trophies");
}

this.player.updateRank();
console.log(`Rank: ${this.player.rank} | Trophies: ${this.player.trophies}`);

} }

// START GAME const player = new Player("You"); const league = new PowerLeague(player);

// Play 5 matches for (let i = 0; i < 5; i++) { league.playMatch(); }
