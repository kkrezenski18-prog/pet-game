<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Pet Hatchers Tycoon Full</title>
<style>
body{font-family:Arial;background:#1e1e2f;color:white;padding:20px;}
h1{color:#ffd700;}
button{padding:8px;margin:4px;border-radius:8px;border:none;cursor:pointer;}
.panel{background:#2b2b40;padding:15px;border-radius:12px;margin-bottom:15px;}
.pet{background:#3a3a5c;padding:6px;margin:4px;border-radius:6px;}
.egg-plot{width:50px;height:50px;border-radius:50%;display:inline-block;margin:5px;background:#ffd700;animation:drop 1s;}
@keyframes drop{0%{transform:translateY(-60px)}100%{transform:translateY(0)}}
</style>
</head>
<body>

<h1>🐾 Pet Hatchers Tycoon Full</h1>
<h2>💰 Money: $<span id="moneySpan">100</span></h2>
<h3>💵 Money/sec: <span id="mpsSpan">0</span></h3>
<h4>⏳ Shop Restock: <span id="timer">6:00:00</span></h4>

<div class="panel"><h2>🏪 Egg Shop</h2><div id="shopEggs"></div></div>
<div class="panel"><h2>⬇️ Egg Plots (click to hatch)</h2><div id="inventory"></div></div>
<div class="panel"><h2>🐶 Pets</h2><div id="petsDiv"></div></div>
<div class="panel"><h2>⚙️ Money Slots</h2><div id="slots"></div></div>
<div class="panel"><h2>💸 Sell Shop</h2><div id="sellPets"></div></div>
<div class="panel"><h2>🧪 Mutation Machine</h2><button onclick="mutatePets()">Mutate 2 Pets ($500)</button></div>
<div class="panel"><h2>⚔️ Battle Arena</h2><button onclick="battle()">Fight!</button><div id="battleLog"></div></div>
<div class="panel"><h2>🛒 Slot Shop</h2>
<p>Money Slots: <span id="slotCount">3</span></p>
<p>Next Slot Price: $<span id="slotPrice">500</span></p>
<button onclick="buySlot()">Buy Slot</button>
</div>
<div class="panel"><h2>💾 Save</h2><button onclick="saveGame()">Save Game</button></div>

<script>
let money=100,pets=[],restockTime=21600,maxSlots=3,slotPrice=500;
let inventory=[];
const eggTypes={Basic:{cost:50},Forest:{cost:120},Ocean:{cost:300},Sky:{cost:800},Cosmic:{cost:2500},Trainer:{cost:5000}};
const rarities={
Basic:[['Common',60,1],['Uncommon',30,2],['Rare',10,5]],
Forest:[['Uncommon',50,3],['Rare',35,7],['Epic',15,15]],
Ocean:[['Rare',50,10],['Epic',35,20],['Legendary',15,60]],
Sky:[['Epic',50,25],['Legendary',35,80],['Mythic',15,200]],
Cosmic:[['Legendary',50,150],['Mythic',35,400],['Divine',15,1000]],
Trainer:[['Trainer',100,0]]
};
const petNames={
Common:['Dog','Cat','Bunny','Mouse'],
Uncommon:['Fox','Deer','Owl','Frog'],
Rare:['Wolf','Tiger','Bear','Shark'],
Epic:['Phoenix','Unicorn','Griffin'],
Legendary:['Dragon','Hydra','Leviathan'],
Mythic:['Void Serpent','Star Golem'],
Divine:['Celestial Dragon','Angel Phoenix'],
Trainer:['Ancient Owl','Wise Slime','Mind Dragon','Time Spirit']
};
const sellValues={Common:20,Uncommon:50,Rare:150,Epic:400,Legendary:1200,Mythic:3000,Divine:8000};
const rarityIcons={Common:"🐶",Uncommon:"🦊",Rare:"🐺",Epic:"🦄",Legendary:"🐉",Mythic:"🌌",Divine:"✨",Trainer:"📘"};

function randomPet(egg){
 let roll=Math.random()*100,sum=0;
 for(let r of rarities[egg]){
  sum+=r[1];
  if(roll<=sum){
   let name=petNames[r[0]][Math.floor(Math.random()*petNames[r[0]].length)];
   return {name,rarity:r[0],baseMps:r[2],level:1,xp:0,equipped:false,power:50,mutation:null,ability:null,isTrainer:r[0]==="Trainer",xpBoost:r[0]==="Trainer"?1.5:1};
  }
 }
}

let shopStock={};

function buyEgg(type){if(shopStock[type]<=0||money<eggTypes[type].cost)return;money-=eggTypes[type].cost;shopStock[type]--;inventory.push(type);updateUI();}
function hatchEgg(i){let egg=inventory[i];pets.push(randomPet(egg));inventory.splice(i,1);updateUI();}
function sellPet(i){money+=sellValues[pets[i].rarity]||0;pets.splice(i,1);updateUI();}
function restockShop(){shopStock={Basic:999};let keys=Object.keys(eggTypes).filter(e=>'Basic'!=e);let count=Math.floor(Math.random()*4)+2;for(let i=0;i<count;i++){let k=keys[Math.floor(Math.random()*keys.length)];shopStock[k]=(shopStock[k]||0)+Math.floor(Math.random()*5)+3;}restockTime=21600;}
function saveGame(){localStorage.setItem('phSave',JSON.stringify({money,pets,inventory,shopStock,restockTime,maxSlots,slotPrice}));}
function loadGame(){let d=localStorage.getItem('phSave');if(!d)return;let save=JSON.parse(d);money=save.money;pets=save.pets;inventory=save.inventory;shopStock=save.shopStock;restockTime=save.restockTime;maxSlots=save.maxSlots||3;slotPrice=save.slotPrice||500;}
function xpNeeded(level){return Math.floor(50*Math.pow(level,1.4));}
function addXP(pet,amount){amount=Math.floor(amount*xpMultiplier());pet.xp+=amount;while(pet.xp>=xpNeeded(pet.level)){pet.xp-=xpNeeded(pet.level);pet.level++;pet.baseMps=Math.floor(pet.baseMps*1.15);pet.power+=10;}}
function xpMultiplier(){return pets.filter(p=>p.equipped&&p.isTrainer).reduce((m,p)=>m*p.xpBoost,1);}
function petMps(p){if(p.isTrainer)return 0;let mult=1+(p.level-1)*0.1;return Math.floor(p.baseMps*mult);}
function moneyPerSecond(){return pets.filter(p=>p.equipped).reduce((sum,p)=>sum+petMps(p),0);}
function equipPet(i){let eq=pets.filter(p=>p.equipped).length;if(eq>=maxSlots)return;pets[i].equipped=true;updateUI();}
function unequipPet(i){pets[i].equipped=false;updateUI();}
function renderSlots(){slots.innerHTML="";pets.filter(p=>p.equipped).forEach(p=>{let d=document.createElement("div");d.className="pet";d.textContent=rarityIcons[p.rarity]+" "+p.name;slots.appendChild(d);});}
function mutatePets(){if(pets.length<2||money<500)return;money-=500;let p1=pets.pop();let p2=pets.pop();let mutations=["Fire","Lightning","Rainbow","Shadow"];let mut=mutations[Math.floor(Math.random()*mutations.length)];let newPet={name:p1.name+"-"+p2.name,rarity:p1.rarity,mps:Math.floor((p1.baseMps+p2.baseMps)*1.5),mutation:mut,level:Math.max(p1.level,p2.level),power:(p1.power||10)+(p2.power||10),equipped:false,xp:0,ability:null,isTrainer:false,xpBoost:1};pets.push(newPet);updateUI();}
function randomAbility(){let abilities=["Shield","Crit","Greedy","Drain"];return abilities[Math.floor(Math.random()*abilities.length)];}
function petPower(p){let power=p.power+p.level*5;if(p.ability==="Crit"&&Math.random()<0.25)power*=2;if(p.mutation==="Lightning")power*=1.2;return Math.floor(power);}
function battle(){if(pets.length===0)return;let pet=pets[Math.floor(Math.random()*pets.length)];let enemyPower=Math.floor(Math.random()*200)+50;let log=document.getElementById("battleLog");if(petPower(pet)>enemyPower){money+=200;addXP(pet,40);pet.ability=pet.ability||randomAbility();log.innerText=pet.name+" WON! Level "+pet.level;}else{addXP(pet,10);log.innerText=pet.name+" lost, but gained XP.";}updateUI();}
function buySlot(){if(money<slotPrice)return;money-=slotPrice;maxSlots++;slotPrice=Math.floor(slotPrice*1.75);updateUI();}
function updateUI(){
 moneySpan.textContent=Math.floor(money);
 mpsSpan.textContent=moneyPerSecond();
 shopEggs.innerHTML='';for(let e in shopStock){if(shopStock[e]>0){let b=document.createElement('button');b.textContent=`${e} Egg ($${eggTypes[e].cost}) | Stock: ${shopStock[e]}`;b.onclick=()=>buyEgg(e);shopEggs.appendChild(b);}}
 let inventoryDiv=document.getElementById('inventory');inventoryDiv.innerHTML='';pets.forEach((p,i)=>{let div=document.createElement('div');div.className='pet';let icon=rarityIcons[p.rarity]||"🐾";div.innerHTML=`${icon} <b>${p.name}</b> (${p.rarity}) Lv ${p.level} XP ${p.xp}/${xpNeeded(p.level)}<br>+${petMps(p)} 💰/sec ${p.isTrainer?"📘 Trainer":""}<br><button onclick="${p.equipped?`unequipPet(${i})`:`equipPet(${i})`}">${p.equipped?"Unequip":"Equip"}</button>`;inventoryDiv.appendChild(div);});
 petsDiv.innerHTML='';sellPets.innerHTML='';pets.forEach((p,i)=>{petsDiv.innerHTML+=`<div class='pet'>${p.name} (${p.rarity}) +${petMps(p)}/s</div>`;sellPets.innerHTML+=`<div class='pet'>${p.name} <button onclick='sellPet(${i})'>Sell</button></div>`;});
 renderSlots();
 slotCount.textContent=maxSlots;
 slotPriceSpan.textContent=slotPrice;
}

setInterval(()=>{money+=moneyPerSecond();restockTime--;if(restockTime<=0)restockShop();let h=Math.floor(restockTime/3600),m=Math.floor((restockTime%3600)/60),s=restockTime%60;timer.textContent=`${h}:${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}`;updateUI();},1000);

loadGame();
if(!Object.keys(shopStock).length)restockShop();
updateUI();

</script>
</body>
</html>
