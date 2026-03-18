<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Snake — Ultimate Deluxe Web</title>
<style>
body {
    margin:0;
    background:#02040a;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    font-family:Consolas;
}
canvas {
    display:block;
}
</style>
</head>
<body>
<canvas id="game" width="768" height="528"></canvas>
<script>
// ================= CONFIG =================
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

const TAILLE_CASE = 24;
const NB_COLONNES = 32;
const NB_LIGNES = 22;
let VITESSE = 130;

const skins = ["Neon Vert","Neon Bleu","Lave","Glace","Arc-en-ciel","Or","Ombre","Pixel Retro","Alien","Bonbon","Galaxy","Toxic","Plasma","Cristal","Obsidienne"];
let skinIndex = 0;
const effets = ["Explosion","Feu","Glace","Arc-en-ciel"];
let effetIndex = 0;
let modeFantome = false;
let modeTunnel = false;
let bonusAimant = true;
let bonusVitesse = true;

let menuOptions = ["Skin","Particule","Mode Fantôme","Mode Tunnel","Bonus Aimant","Bonus Vitesse","JOUER"];
let menuIndex = 0;
let etat = "menu";

// ================ GAME STATE ================
let snake = [{x:16,y:11}];
let direction = {x:1,y:0};
let nextDirection = {x:1,y:0};
let pomme = {x:Math.floor(Math.random()*NB_COLONNES), y:Math.floor(Math.random()*NB_LIGNES)};
let score = 0;
let highscore = localStorage.getItem("snakeHighscore") || 0;

// ================= INPUT ===================
document.addEventListener("keydown", e=>{
    if(etat=="menu") return menuKey(e);
    if(e.key=="ArrowUp" && direction.y==0) nextDirection={x:0,y:-1};
    if(e.key=="ArrowDown" && direction.y==0) nextDirection={x:0,y:1};
    if(e.key=="ArrowLeft" && direction.x==0) nextDirection={x:-1,y:0};
    if(e.key=="ArrowRight" && direction.x==0) nextDirection={x:1,y:0};
});

// ================= MENU ====================
function menuKey(e){
    if(e.key=="ArrowUp") menuIndex=(menuIndex-1+menuOptions.length)%menuOptions.length;
    if(e.key=="ArrowDown") menuIndex=(menuIndex+1)%menuOptions.length;
    if(e.key=="ArrowLeft") changeOption(-1);
    if(e.key=="ArrowRight") changeOption(1);
    if(e.key=="Enter" && menuIndex==6) startGame();
    drawMenu();
}

function changeOption(s){
    switch(menuIndex){
        case 0: skinIndex=(skinIndex+s+skins.length)%skins.length; break;
        case 1: effetIndex=(effetIndex+s+effets.length)%effets.length; break;
        case 2: modeFantome=!modeFantome; break;
        case 3: modeTunnel=!modeTunnel; break;
        case 4: bonusAimant=!bonusAimant; break;
        case 5: bonusVitesse=!bonusVitesse; break;
    }
}

function drawMenu(){
    ctx.fillStyle="#02040a";
    ctx.fillRect(0,0,canvas.width,canvas.height);

    ctx.fillStyle="#33ffaa";
    ctx.font="32px Consolas";
    ctx.fillText("SNAKE — ULTIMATE DELUXE", canvas.width/2-220, 60);

    ctx.font="22px Consolas";
    menuOptions.forEach((opt,i)=>{
        let text = opt;
        if(i==0) text += `: ${skins[skinIndex]}`;
        if(i==1) text += `: ${effets[effetIndex]}`;
        if(i==2) text += `: ${modeFantome?"ON":"OFF"}`;
        if(i==3) text += `: ${modeTunnel?"ON":"OFF"}`;
        if(i==4) text += `: ${bonusAimant?"ON":"OFF"}`;
        if(i==5) text += `: ${bonusVitesse?"ON":"OFF"}`;
        ctx.fillStyle=(i==menuIndex)?"#33ffaa":"#fff";
        ctx.font=(i==menuIndex)?"26px Consolas":"22px Consolas";
        ctx.fillText(text, canvas.width/2-120, 150+i*50);
    });
}

// ================= GAME FUNCTIONS =================
function startGame(){
    etat="game";
    snake=[{x:16,y:11}];
    direction={x:1,y:0};
    nextDirection={x:1,y:0};
    pomme={x:Math.floor(Math.random()*NB_COLONNES), y:Math.floor(Math.random()*NB_LIGNES)};
    score=0;
    VITESSE=130;
}

function gameLoop(){
    if(etat!="game") return;

    direction = nextDirection;
    let tete = {x:snake[0].x + direction.x, y:snake[0].y + direction.y};

    // collisions
    let collision = snake.some(s=>s.x==tete.x && s.y==tete.y);
    if(!modeTunnel && (tete.x<0 || tete.x>=NB_COLONNES || tete.y<0 || tete.y>=NB_LIGNES || (!modeFantome && collision))){
        alert("Game Over! Score: "+score);
        if(score>highscore){ highscore=score; localStorage.setItem("snakeHighscore",highscore);}
        etat="menu"; menuIndex=0; drawMenu();
        return;
    }

    if(modeTunnel){
        if(tete.x<0) tete.x=NB_COLONNES-1;
        if(tete.x>=NB_COLONNES) tete.x=0;
        if(tete.y<0) tete.y=NB_LIGNES-1;
        if(tete.y>=NB_LIGNES) tete.y=0;
    }

    snake.unshift(tete);

    // manger pomme
    if(tete.x==pomme.x && tete.y==pomme.y){
        score++;
        pomme={x:Math.floor(Math.random()*NB_COLONNES), y:Math.floor(Math.random()*NB_LIGNES)};
        if(bonusVitesse) VITESSE=Math.max(60,VITESSE*0.95);
    } else {
        snake.pop();
    }

    drawGame();
}

function drawGame(){
    ctx.fillStyle="#02040a";
    ctx.fillRect(0,0,canvas.width,canvas.height);

    // bordure couleur selon skin
    let borderColor = "#33ffaa";
    if(skinIndex==0) borderColor="#33ffaa";
    else if(skinIndex==1) borderColor="#3399ff";
    else if(skinIndex==2) borderColor="#ff5500";
    else if(skinIndex==3) borderColor="#aaffff";
    else if(skinIndex==4) borderColor="#ff00ff"; // Arc-en-ciel bordure fixe
    else if(skinIndex==5) borderColor="#ffd700";
    else if(skinIndex==6) borderColor="#555555";
    else if(skinIndex==7) borderColor="#ff77ff";
    else if(skinIndex==8) borderColor="#00ff00";
    else if(skinIndex==9) borderColor="#ff77aa";
    else if(skinIndex==10) borderColor="#7733ff";
    else if(skinIndex==11) borderColor="#00ff77";
    else if(skinIndex==12) borderColor="#ff00ff";
    else if(skinIndex==13) borderColor="#99ffff";
    else if(skinIndex==14) borderColor="#222222";

    ctx.strokeStyle = borderColor;
    ctx.lineWidth = 4;
    ctx.strokeRect(0,0,NB_COLONNES*TAILLE_CASE, NB_LIGNES*TAILLE_CASE);

    // pomme
    ctx.fillStyle="#ff3300";
    ctx.beginPath();
    ctx.arc(pomme.x*TAILLE_CASE + TAILLE_CASE/2, pomme.y*TAILLE_CASE + TAILLE_CASE/2, TAILLE_CASE/2, 0, Math.PI*2);
    ctx.fill();

    // serpent rond
    snake.forEach((s,i)=>{
        let color = "#33ffaa";
        if(skinIndex==0) color="#33ffaa";
        else if(skinIndex==1) color="#3399ff";
       