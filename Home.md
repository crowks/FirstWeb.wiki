<!DOCTYPE html>
<html>
    <head>
       
<title> College Ideas </title>
    </head>
    <style>
        .study{width:1450px;
        height:500px}
        
        h1{
            float:right;
            margin-left: 450px;
            margin-top: -300px;
            position: absolute;
            font-size: 90px;
            color: #175985;
        text-shadow: 2px 2px navy;
        text-decoration: underline 3px darkseagreen;
            text-decoration-color: darkseagreen
        text-decoration-style:solid}
        
            
             h3{
            float:right;
            margin-left: 700px;
            margin-top: -360px;
            position: absolute;
            font-size: 40px;
           color:darkseagreen;
                 text-shadow: 2px 2px green ;}
        .main-button{
            margin-top: -330px;
            margin-left: 90px;}
          
           ul {
  color:#000;
}
                : 
        }
            *{
    box-sizing: border-box;
    
}
html,body{
    margin: 0 auto;
    padding: 0;
    height: 100%;
    width:100%;
    background: white;
    font-family:serif
}
ul, li{
    margin: 0 auto;
    padding: 0;
    list-style: none;
}


.drop-down{
    padding: 25px;
    position: absolute;
    width: 100%;
    height: auto;
    background: cornflowerblue;
    top: -100%;
    transition: top 0.4s ease-in-out;
   box-shadow: 0 0 30px 4px #333;
    z-index: 3;
    
}
header h1 {
    line-height: 45px;
    font-size: 2rem;
    color: cyan;
    margin-left: 10px; 
    display: inline;
    float: left;} 
}
header li {
    line-height: 45px;
    font-size: 2rem;
    color: cyan;
    margin: 0; 
    display: inline;
    float: left;} 
}
.drop-down li{
    height: 50px;
        line-height: 50px;
    border-bottom: 1px solid white;
        border-top: 1px solid white;
            text-align: center
}

.drop-down li: nth-child(1){
    border-top:0
}

.drop-down li: nth-child(4){
    border-top:0
}

drop-down li: hover{
    background: #20638f;
    width: 200px;
    border-radius: 50px;
}


.drop-down a{
    display: block;
        font-size: 14pt;
    color: navy;
    text-decoration: none;
    font-family:serif;
        text-transform:uppercase;
    text-align: start
}

.drop-down h1{
    font-family:serif;
        font-size: 20pt;
    text-align: center;
    color:black;
    letter-spacing:2px;
    
    
}


.menu{
    box-sizing:content-box !important;
    position: fixed;
    top: 25px;
    right: 25px;
    width: 75px;
    height:75px;
    text-align: center;
    border: 3px solid white;
    background: #2980b9;
    z-index: 999;
    color: cyan;
}

.menu:hover{
    background: lighten(#2980b9,5%);
    
}


.menu a{
    display: block;
    text-decoration: none;
    font-size: 46pt;
    font-weight: lighter;
    color:white;
    margin: 0 auto;
}

.menu .close{
    display: none;
}

.trigger{
    animation: menu-spin-back 0.4s ease-in-out;
    animation-fill-mode: forwards;
    
}

}

.close{
    animation: menu-spin 0.4s ease-in-out;
    animation-fill-mode: forwards;
    
}



@keyframes menu-spin{
    50%{
    border-radius: 100%;
    }
    100%{
        border-radius: 100%;
        transform: rotate(180deg);
    }
}

@keyframes menu-spin-back
50%{
    border-radius: 0;
    
}


100%{
    border-radius: 0;
    transform: rotate(-180deg);
}
*{
    box-sizing: border-box;
}

.main-banner a{
    display: inline-block;
    font-size: 15px;
    padding: 15px 30px;
    background-color: #ed563b;
    color: white;
    text-align: center;
    font-weight: 400;
    transition: all 0.3s;
    border-radius: 50px;
    text-decoration: none;
    font-family: serif;
    margin-left: 670px;
    margin-bottom: 1000px;
    position: absolute;
    
}

.main-banner a:hover{
    background-color: #f9735b;
    text-decoration: none;
    position: absolute;

}

.main-button{
    position: absolute;
    text-align: center;
    width: 80%;
    left: 0%;
    top: 100%;
    transform: translate(-50%,-50%);
   
}

.down{
    top:0;
    transition: top 0.4s ease-in-out;
}




        
    </style>

    
<body> 
    <header>
        
    <div class="drop-down">   
        <nav role="navigation">
            <h1>-Navigation-</h1>
            <ul>
                <li><a href="">HOME</a></li>
                <li><a href="">ACADEMIC</a></li>
                <li><a href="">ATHLETIC</a></li>
                <li><a href="">EMPLOYMENT</a></li>
                <li><a href="">EXTRA CURRICS</a></li>
                <li><a href="">HONORS</a></li>
            
        </ul>
         
    </nav>
 </div>
<div class="menu">
    <a href="#" class="trigger">&equiv;</a>
     <a href="#" class="close">&times;</a>
    </div>
        
     </header>
<div class="main-banner">
    <img id="#bg-img">
    <img src="https://i.pinimg.com/originals/64/7d/a0/647da0571d433b7695a780785d538c48.png" class="study">
   
    <h1> COLLEGE IDEAS</h1>
    <h3> Hannah Stone</h3>
        
          <div class="main-button">
              <a href=""> Discover</a>
          </div>
          
    
    </div>
    <p> This the first website was designed from scratch by Hannah Stone. Languages used include CSS, HTML, and JavaScript. 
    
    </p>
  
   <script src="https://code.jquery.com/jquery-2.2.4.js"></script>
    <script>
    $('.menu a').click(function(){
        $('.trigger').toggle('round');
        $('.menu').toggleClass('round');
        $('.close').toggle();
        $('.drop-down').toggleClass('down');
    })
    </script>
    
    
