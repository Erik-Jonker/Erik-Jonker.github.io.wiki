```javascript
export default {
  methods:{
    //returns an array of colors
    getRandomColors(howMany = 1, excludeColors = [], type='rgb', opacity=1, random=false){

      if(howMany > this.mdColors.length) {
        console.error('Cannot request more than ' + this.mdColors.length +' colors');
        return [];
      }

      let colors = [];

      let response = [];

      //For speed optimization, duplicate the array of colors and remove the selected colors
      //to avoid duplicate selections and forcing the loop to run longer
      if(type==='hex' || type==='hexadecimal') {
        colors = this.mdColors;
        if(excludeColors.length>0)
        {
          colors = colors.filter(val=>!excludeColors.includes(val));
        }
      }
      else if(type==='rgb' || type==='rgba')
      {
        colors = JSON.parse(JSON.stringify(this.mdColors));
        for(let i = 0; i < this.mdColors.length; i++){
          colors[i] = this.hexToRgb(colors[i],opacity);
        }
        if(excludeColors.length>0)
        {
          colors = colors.filter(val=>!excludeColors.includes(val));
        }
      }
      else {
        console.error('Unsupported color type');
        return [];
      }

      for(let i = 0; i < howMany; i++){

        //Check if colors must render in sequence or random
        let idx=i;
        if(random)
          idx = Math.floor(Math.random() * (this.mdColors.length-1));
        else
          idx=i;

        //Failsafe to avoid duplicate colors but probably will not trigger
        if(excludeColors.indexOf(colors[idx]) >= 0 || response.indexOf(colors[idx]) >= 0)
        {
          i--;
        }
        else {
          response.push(colors[idx]); //add the color to the pallet
          colors = colors.filter(val=>val!==colors[idx]); //remove the color from selectable colors
        }
      }

      return response;
    },
    hexToRgb(hex, opacity=0.5){
      if(!hex) return 'rgb(0,0,0)';

      hex.toString();

      hex=hex.replace('#','');

      let r = parseInt(hex.substring(0,2),16).toString(10);
      let g = parseInt(hex.substring(2,4),16).toString(10);
      let b = parseInt(hex.substring(4,6),16).toString(10);

      return 'rgba('+r+','+g+','+b+','+opacity+')';
    }
  },
  data(){
    return {
      mdColors: [
        "#4E79A7","#F28E2B","#E15759","#76B7B2","#59A14F","#EDC948","#B07AA1","#FF9DA7","#9C755F","#BAB0AC","#A0CBE8",
        "#FFBE7D","#8CD17D","#B6992D","#F1CE63","#499894","#86BCB6","#FF9D9A","#79706E","#D37295","#FABFD2","#D4A6C8",
        "#9D7660","#D7B5A6","#1170aa","#fc7d0b","#a3acb9","#57606c","#5fa2ce","#c85200","#7b848f","#a3cce9","#ffbc79",
        "#c8d0d9","#b9ddf1","#afd6ed","#a5cfe9","#9bc7e4","#92c0df","#89b8da","#80b0d5","#79aacf","#72a3c9","#6a9bc3",
        "#6394be","#5b8cb8","#5485b2","#4e7fac","#4878a6","#437a9f","#3d6a98","#376491","#305d8a","#2a5783","#ffc685",
        "#fcbe75","#f9b665","#f7ae54","#f5a645","#f59c3c","#f49234","#f2882d","#f07e27","#ee7422","#e96b20","#e36420",
        "#db5e20","#d25921","#ca5422","#c14f22","#b84b23","#af4623","#a64122","#9e3d22","#b3e0a6","#a5db96","#98d687",
        "#8ed07f","#85ca77","#7dc370","#75bc69","#6eb663","#67af5c","#61a956","#59a253","#519c51","#49964f","#428f4d",
        "#398949","#308344","#2b7c40","#27763d","#256f3d","#24693d","#ffbeb2","#feb4a6","#fdab9b","#fca290","#fb9984",
        "#fa8f79","#f9856e","#f77b66","#f5715d","#f36754","#f05c4d","#ec5049","#e74545","#e13b42","#da323f","#d3293d",
        "#ca223c","#c11a3b","#b8163a","#ae123a","#eec9e5","#eac1df","#e6b9d9","#e0b2d2","#daabcb","#d5a4c4","#cf9dbe",
        "#ca96b8","#c48fb2","#be89ac","#b882a6","#b27ba1","#aa759d","#a27099","#9a6a96","#926591","#8c5f86","#865986",
        "#81537f","#7c4d79","#eedbbd","#ecd2ad","#ebc994","#eac085","#e8b777","#e5ae6c","#e2a562","#de9d5a","#d99455",
        "#d38c54","#ce8451","#c9784d","#c47247","#c16941","#bd6036","#b85636","#b34d34","#ad4433","#a63d32","#9f3632",
        "#d5d5d5","#cdcecd","#c5c7c6","#bcbfbe","#b4b7b7","#acb0b1","#a4a9ab","#9ca3a4","#939c9e","#8b9598","#848e93",
        "#7c878d","#758087","#6e7a81","#67737c","#616c77","#5b6570","#555f6a","#4f5864","#49525e","#dcd4d0","#d4ccc8",
        "#cdc4c0","#c5bdb9","#beb6b2","#b7afab","#b0a7a4","#a9a09d","#a29996","#9b938f","#948c88","#8d8481","#867e7b",
        "#807774","#79706e","#736967","#6c6260","#665c51","#5f5654","#59504e","#bce4d8","#aedcd5","#a1d5d2","#95cecf",
        "#89c8cc","#7ec1ca","#72bac6","#66b2c2","#59acbe","#4ba5ba","#419eb6","#3b96b2","#358ead","#3586a7","#347ea1",
        "#32779b","#316f96","#2f6790","#2d608a","#2c5985","#f4d166","#f6c760","#f8bc58","#f8b252","#f7a84a","#f69e41",
        "#f49538","#f38b2f","#f28026","#f0751e","#eb6c1c","#e4641e","#de5d1f","#d75521","#cf4f22","#c64a22","#bc4623",
        "#b24223","#a83e24","#9e3a26","#e3cd62","#d3c95f","#c3c55d","#b2c25b","#a3bd5a","#93b958","#84b457","#76af56",
        "#67a956","#5aa355","#4f9e53","#479751","#40914f","#3a8a4d","#34844a","#2d7d45","#257740","#1c713b","#146c36",
        "#f5c75f","#f6bc58","#f7b254","#f9a750","#fa9d4f","#fb934d","#f7894b","#f47f4a","#f0774a","#eb6349","#e66549",
        "#e15c48","#dc5447","#d64c45","#d04344","#ca3a42","#c43141","#bd273f","#b71d3e","#b60a1c","#e39802","#309143",
        "#e03531","#f0bd27","#51b364","#ff684c","#ffda66","#8ace7e","#4f6980","#849db1","#a2ceaa","#638b66","#bfbb60",
        "#f47942","#fbb04e","#b66353","#d7ce9f","#b9aa97","#7e756d","#6388b4","#ffae34","#ef6f6a","#8cc2ca","#55ad89",
        "#c3bc3f","#bb7693","#baa094","#a9b5ae","#767676","#8175aa","#6fb899","#31a1b3","#ccb22b","#a39fc9","#94d0c0",
        "#959c9e","#027b8e","#9f8f12","#eb1e2c","#fd6f30","#f9a729","#f9d23c","#5fbb68","#64cdcc","#91dcea","#a4a4d5",
        "#bbc9e5","#bfb202","#b9ca5d","#cf3e53","#f1788d","#00a2b3","#97cfd0","#f3a546","#f7c480","#90728f","#b9a0b4",
        "#9d983d","#cecb76","#e15759","#ff9888","#6b6b6b","#bab2ae","#aa8780","#dab6af","#4e9f50","#87d180","#ef8a0c",
        "#fcc66d","#3ca8bc","#98d9e4","#94a323","#c3ce3d","#a08400","#f7d42a","#26897e","#8dbfa8","#466f9d","#91b3d7",
        "#ed444a","#feb5a2","#9d7660","#d7b5a6","#3896c4","#a0d4ee","#ba7e45","#39b87f","#c8133b","#ea8783","#8074a8",
        "#c6c1f0","#c46487","#ffbed1","#9c9290","#c5bfbe","#9b93c9","#ddb5d5","#7c7270","#f498b6","#b173a0","#c799bc",
        "#1ba3c6","#2cb5c0","#30bcad","#21B087","#33a65c","#57a337","#a2b627","#d5bb21","#f8b620","#f89217","#f06719",
        "#e03426","#f64971","#fc719e","#eb73b3","#ce69be","#a26dc2","#7873c0","#4f7cba","#d45b21","#f69035","#d9d5c9",
        "#77acd3","#4f81af","#2b5c8a","#a3123a","#e33f43","#f8816b","#ced7c3","#73ba67","#44914e","#45934d","#c9dad2",
        "#77a9cf","#4e7fab","#a90c38","#e03b42","#f87f69","#dfd4d1","#7eaed3","#5383af","#2e5a87","#e33e43","#d9d9d9",
        "#a0a7a8","#707c83","#ad9024","#c1a33b","#d4b95e","#e3d8cf","#d4a3c3","#c189b0","#ac7299","#be2a3e","#e25f48",
        "#f88f4d","#90b960","#4b9b5f","#22763f","#33608c","#9768a5","#e7718a","#f6ba57","#ed7846","#d54c45","#b81840",
        "#e36621","#fcad52","#ffffff","#95c5e1","#5b8fbc","#ee574d","#fdac9e","#91d183","#539e52","#529c51","#8fd180",
        "#95c1dd","#598ab5","#ec534b","#feaa9a","#9ac4e1","#5c8db8","#fdac9d","#bdc0bf","#7d888d","#ffcc9e","#f9d4b6",
        "#f0dccd","#e5e5e5","#dae1ea","#cfdcef","#c4d8f3","#529985","#6c9e6e","#99b059","#dbcf47","#ebc24b","#e3a14f",
        "#c26b51","#feffd9","#f2fabf","#dff3b2","#c4eab1","#94d6b7","#69c5be","#41b7c4","#e0e3e8","#dbe1ea","#d5dfec",
        "#d0dcef","#cadaf1","#ebe1d9","#f0ddcd","#f5d9c2","#fdd0aa",
      ]
    }
  }
}
```