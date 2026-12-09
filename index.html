//1.THEME PICKER(COLOR PALETTES)
const root=document.documentElement;
const toggle=document.getElementById("color-changer");
const menu=document.getElementById("theme-menu");
const saved=localStorage.getItem("theme")||"fall";
root.setAttribute("data-theme",saved);
function openMenu(shouldOpen){
    menu.hidden=!shouldOpen;
    toggle.setAttribute("aria-expanded",shouldOpen)
}
toggle.addEventListener("click",(e)=>{
    e.stopPropagation();
    openMenu(menu.hidden);
})
window.addEventListener("click",()=>{
   openMenu(false) 
})
const themeButtons=menu.querySelectorAll("button[data-theme]")
themeButtons.forEach((btn)=>{
    btn.addEventListener("click",()=>{
        const selectedTheme=btn.getAttribute("data-theme");
        root.setAttribute("data-theme",selectedTheme);
        localStorage.setItem("theme",selectedTheme);
        openMenu(false);
    })
})
document.addEventListener('DOMContentLoaded',function(){
    //NAVIGATION BETWEEN PAGES
    const allViews=[
        document.getElementById("explore"),
        document.getElementById("viewSaved"),
        document.getElementById("viewTips"),
        document.getElementById("viewUpload")
    ]
const allNavButtons=[
    document.getElementById("featured"),
    document.getElementById("seasonal"),
    document.getElementById("by-ingredient"),
    document.getElementById("saved"),
    document.getElementById("baking-tips"),
    document.getElementById("post-recipe")
]
const title= document.getElementById("search-title")
const subtitle=document.getElementById("search-description")
const filterCategory=document.getElementById("category-filter")
const filterSeason=document.getElementById("season-filter")
const filterIngredient=document.getElementById("filterIngredient")
const ingredientFilterContainer=document.getElementById("ingredientFilterContainer")
let currentMode='featured';
function showPage(viewId, buttonId){
    for(let i=0;i<allViews.length;i++){allViews[i].classList.remove('active-view');
    }
    for(let i=0;i<allNavButtons.length;i++){allNavButtons[i].classList.remove('active');

    }
    ingredientFilterContainer.classList.add('hidden');
    document.getElementById(viewId).classList.add('active-view')
    document.getElementById(buttonId).classList.add('active');


}

document.getElementById('featured').addEventListener('click',function(){
    showPage('explore','featured')
    currentMode='featured'
    title.innerHTML='Explore<span>Recipes</span>';
    subtitle.textContext='Find the perfect bake for any occasion!';
    filterCategory.value="";
    filterSeason.value="";
    filterIngredient.value="";
})
document.getElementById('saved').addEventListener('click',function(){
    showPage('viewSaved','saved')
    currentMode='saved'
})
document.getElementById('by-ingredient').addEventListener('click',function(){
    showPage('explore','by-ingredient')
    currentMode='ingredients'
    title.innerHTML='By<span>Ingredient</span>';
    subtitle.textContext='Got something in the pantry? Find what to make!';
    ingredientFilterContainer.classList.remove('hidden');
})
document.getElementById('seasonal').addEventListener('click',function(){
    showPage('explore','seasonal')
    currentMode='seasonal'
    title.innerHTML='Seasonal<span>Baking</span>';
    subtitle.textContext='Pies for Fall, Sugar Cookies for Winter!';

})
document.getElementById('baking-tips').addEventListener('click',function(){
    showPage('viewTips','baking-tips')
})
document.getElementById('post-recipe').addEventListener('click',function(){
    showPage('viewUpload','post-recipe')
})
})
