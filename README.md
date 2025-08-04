let nomeDoHeroi = "Guardião da Luz";
let xpDoHeroi = 8500;
let nivel;



 if ( xpDoHeroi <= 1000) {
      nivel = "Ferro";
    }
else if(xpDoHeroi >= 1001 && xpDoHeroi <= 2000) {
        nivel = "Bronze";
}

else if(xpDoHeroi >=  2001  && xpDoHeroi <= 5000) {
        nivel = "Prata";
}

else if( xpDoHeroi >= 5001   && xpDoHeroi <= 7000) {
       nivel = "Ouro";
    }

 else if(xpDoHeroi >= 7001 && xpDoHeroi <= 8000 ) {
    nivel = "Platina";
}
else if( xpDoHeroi >= 8000 && xpDoHeroi <= 9000) {
    nivel = "Ascendente";
   
}
else if (xpDoHeroi >= 9001 && xpDoHeroi <= 10000) {
    nivel ="Imortal"
    
} else {
    nivel = "Radiante"
   
}

console.log(`O Herói de nome ${nomeDoHeroi} está no nível de ${nivel}`);

console.log("\n--- Testando diferentes níveis com um loop ---");
const niveisDeTeste = [500, 1500, 3000, 6500, 7500, 8500, 9500, 11000];

for(let i = 0; i < niveisDeTeste.length; i++) {
    let xpAtual = niveisDeTeste[i];
    let nivelAtual;


if(xpAtual <= 1000){
    nivelAtual = "Ferro";
} else if(xpAtual <= 2000) {
    nivelAtual = "Bronze";
} else if(xpAtual <= 5000){
    nivelAtual = "Prata";
} else if(xpAtual <= 7000) {
    nivelAtual = "Ouro";
} else if(xpAtual = 8000) {
    nivelAtual = "Platina";
} else if (xpAtual <= 9000) {
    nivelAtual = "Ascendente";
}else if (xpAtual <= 10000) {
    nivelAtual = "Imortal";
} else {
    nivelAtual = "Radiante";
}

console.log(`O Herói de nome ${nomeDoHeroi} com XP de ${xpAtual} está no nível de ${nívelAtual}`)

}
