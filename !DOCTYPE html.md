<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
<meta charset="UTF-8">  
<title>Happy New Year</title>  
  
<style>  
body {  
    background: #ffe6f0;  
    font-family: Arial, sans-serif;  
    text-align: center;  
    padding: 30px;  
    overflow-x: hidden;  
}  
  
.container {  
    background: white;  
    border-radius: 20px;  
    padding: 25px;  
    max-width: 450px;  
    margin: auto;  
    box-shadow: 0 0 20px pink;  
}  
  
img {  
    width: 180px;  
}  
  
button, input {  
    background: #ff69b4;  
    border: none;  
    padding: 12px 22px;  
    border-radius: 20px;  
    font-size: 16px;  
    cursor: pointer;  
    margin: 10px;  
    color: white;  
}  
  
input {  
    background: #ffd1e8;  
    color: #333;  
    width: 90%;  
}  
  
.hidden {  
    display: none;  
}  
  
.timer {  
    font-size: 22px;  
    color: red;  
}  
  
.heart {  
    position: fixed;  
    font-size: 24px;  
    animation: float 3s linear forwards;  
}  
  
@keyframes float {  
    0% {opacity:1; transform:translateY(0);}  
    100% {opacity:0; transform:translateY(-200px);}  
}  
  
.shake {  
    animation: shake 0.4s;  
}  
  
@keyframes shake {  
    0% {transform: translateX(0);}  
    25% {transform: translateX(-5px);}  
    50% {transform: translateX(5px);}  
    75% {transform: translateX(-5px);}  
    100% {transform: translateX(0);}  
}  
</style>  
</head>  
  
<body>  
  
<audio id="laughSound">  
    <source src="https://www.soundjay.com/human/female-laugh-01.mp3">  
</audio>  
  
<div class="container" id="box">  
  
<!-- PAGE 0 -->  
<div id="page0">  
    <img src="https://i.imgur.com/2yAfR7y.png">  
    <p>  
        قبل لا نبدي ، شنو الكلمة الي الي دائما اكتبها الج بالجات ك غزل وتضوجين منها  
        <br>  
        ( مساعدة : استعملها للمخاطبة بمكان دانية وتبدي بحرف القاف )  
    </p>  
    <input id="wordInput" placeholder="اكتبي الكلمة هنا">  
    <br>  
    <button onclick="start()">التالي</button>  
</div>  
  
<!-- PAGE 1 -->  
<div id="page1" class="hidden">  
    <img src="https://i.imgur.com/5ZQZQ9L.png">  
    <h3>ياهلا باحلى بنية بالدنيا كلها ، دويدني الحلوة</h3>  
    <p>صُنِعَ بواسطة المخلص لكِ محمد</p>  
    <button onclick="goTo('page2')">التالي</button>  
</div>  
  
<!-- PAGE 2 -->  
<div id="page2" class="hidden">  
    <img src="https://i.imgur.com/MT0G0QJ.png">  
    <p>  
        يرجى الاجابة بكامل الصراحة لان الصفحة التالية تعتمد على هذا الجواب ،  
        ترة ادري شراح تختارين وصممته على اختيارج 😏  
    </p>  
    <h3>تحبيني؟ 😉</h3>  
    <button onclick="loveYes()">اي احبك هواي ❤️</button>  
    <button onclick="loveNo()">لا ما احبك 😛</button>  
</div>  
  
<!-- WRONG -->  
<div id="pageWrong" class="hidden">  
    <img src="https://i.imgur.com/6kQkC8n.png">  
    <h3>هههههاااي ابلعي راح تبقين ترجعين لذيج الصفحة كلما تختارين لا</h3>  
    <div class="timer" id="countdown">10</div>  
</div>  
  
<!-- PAGE 3 -->  
<div id="page3" class="hidden">  
    <img src="https://i.imgur.com/fpZVdY7.png">  
    <h3>ديلا هيج احسنلج هههههه الا بالعين الحمرة</h3>  
    <button onclick="goTo('page4')">التالي</button>  
</div>  
  
<!-- PAGE 4 -->  
<div id="page4" class="hidden">  
    <img src="https://i.imgur.com/xKkFQzN.png">  
    <p style="text-align:right; line-height:1.9;">  
أكتبكِ لا من غرفة،  
بل من آخر نقطةٍ في قلبي لم تَمَسَّها النجاة.  
الحرارة صفر…  
وأنا أرتديكِ كما يرتدي الجندي اسمه الأخير قبل المعركة،  
أشدّكِ على صدري،  
فأدفأ كما تدفأ الكنائس حين تتعب السماء وتُشعل الشموع.  
<br><br>  
الساعة تقترب من الثانية عشرة،  
والسنة تركع لتغادر،  
وأنتِ الوحيدة التي لا تمرّ في طابور الزمن،  
أنتِ وحدكِ لا تموتين مع الشهور،  
ولا تشيخين مع العقارب،  
أنتِ الوقت حين يخلع ساعته ويصير نبضًا.  
<br><br>  
أحبكِ…  
لا لأن الساعة قالت ذلك،  
ولا لأن الليلة تحتفل،  
بل لأنني منذ عرفتكِ  
لم أعد أعيش في تقويم،  
بل في قلب.  
<br><br>  
سنةٌ تمضي…  
وسنةٌ تأتي…  
وأنتِ تعبرين بينهما كما تعبر الملكات فوق التاريخ،  
تبدئين الأعوام ولا ينتهين بكِ،  
وتجلسين على عروش الأيام  
كأنها خُلقت لأجلك وحدك.  
<br><br>  
لا أطلب من الله ذهبًا،  
ولا قلاعًا،  
ولا نعيمًا يُعدّ بالأرقام،  
أطلبه فقط أن يُبقيني في مملكتك،  
وأن يُبقِيكِ ملكتي الوحيدة  
في وطنٍ اسمه حياتي.  
<br><br>  
أنا جانبكِ الثابت،  
كتفكِ حين يميل العالم،  
ضلَعكِ الذي يحمي قلبك،  
ضحكتكِ حين تُرهقكِ الدموع،  
ملجؤكِ حين تتعب الطرق،  
وأمانكِ حين تخون الجهات.  
<br><br>  
إن قال لكِ العالم إنكِ لا شيء،  
تذكّري أنكِ كل شيء في صدري.  
إن امتلأتِ بالعيوب،  
أنا امتلأت بكِ.  
إن أداروا ظهورهم،  
أنا فتحتُ لكِ قلبي وطنًا.  
إن احتجتِ كتفًا للبكاء،  
أنا أملك اثنين  
وأهديكِ العمر بينهما.  
<br><br>  
أحبكِ بمرّكِ وحلوكِ،  
بفوضاكِ ونظامكِ،  
بصمتكِ وضجيجكِ،  
أحبكِ كما تُحب الأشياء التي لا تتكرر،  
ولا تُشبه إلا نفسها.  
<br><br>  
عيناكِ صباحي،  
وجهكِ مدينتي،  
مشيتكِ طريقي،  
أنا فصلكِ الخامس،  
ويومكِ الثامن،  
وساعتكِ الخامسة والعشرين،  
أنا الممكن حين يخذل،  
والمستحيل حين يرضخ،  
أنا منكِ، ولكِ،  
ولا تنتهي هذه العهود  
إلا إذا انتهيتُ.  
<br><br>  
لغير عينيكِ لم يخفق هذا القلب،  
ولا احترق في نار الشوق،  
ولا عرف الغرام قبل أن تُشرقي.  
<br><br>  
وفي الليلة الأخيرة من هذه السنة …  
أقولها بلا احتفال،  
وبلا زمن،  
وبلا شهود:  
<br><br>  
أنا لكِ،  
كما لم يكن أحدٌ لأحد،  
وكما لن يكون أحدٌ بعدي لأحد.  
<br><br>  
المُخلِص لكِ<br>  
مُحمد  
    </p>  
</div>  
  
</div>  
  
<script>  
function goTo(page){  
    document.querySelectorAll(".container > div").forEach(d=>d.classList.add("hidden"));  
    document.getElementById(page).classList.remove("hidden");  
}  
  
function start(){  
    goTo("page1");  
}  
  
function heart(){  
    const h=document.createElement("div");  
    h.className="heart";  
    h.innerText="❤️";  
    h.style.left=Math.random()*100+"vw";  
    h.style.bottom="0";  
    document.body.appendChild(h);  
    setTimeout(()=>h.remove(),3000);  
}  
  
function loveNo(){  
    document.getElementById("laughSound").play();  
    document.getElementById("box").classList.add("shake");  
    setTimeout(()=>box.classList.remove("shake"),400);  
  
    for(let i=0;i<5;i++) heart();  
  
    goTo("pageWrong");  
    let t=10;  
    countdown.innerText=t;  
    let i=setInterval(()=>{  
        t--;  
        countdown.innerText=t;  
        if(t===0){  
            clearInterval(i);  
            goTo("page2");  
        }  
    },1000);  
}  
  
function loveYes(){  
    for(let i=0;i<15;i++) heart();  
    goTo("page3");  
}  
</script>  
  
</body>  
</html>  
