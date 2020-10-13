<html>
    <head>
        <title>Pepsi </title>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@500&display=swap" rel="stylesheet">
        <link rel="stylesheet" href="style.css">
    </head>
    <body>
        <section class="sec">
            <header>
                <a href="#"><img src="image/logo.png" class="logo"></a>
                <ul>
                <li><a href="">HOME</a></li>
                <li><a href="">Product</a></li>
                <li><a href="">What's New</a></li>
                <li><a href="">Newslatter</a></li>
                <li><a href="">Contact</a></li>
               </ul>
           </header>

           <div class ="content">
               <div class="textbox">
                   <h2>That's what<br><span>I Like</span></h2>
                   <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod 
                    tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam,
                     quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo 
                     consequat.</p>
                     <a href="#">View all Product</a>
               </div>
               <div class="imgbox">
                   <img src="image/pepsi001.png" class="pepsi">
               </div>
           </div>
           <ul class="thumb">
               <li><img src="image/pepsi001.png"onclick="imgSlider('image/pepsi001.png');changeBgColor('#0062be')"></li>
               <li><img src="image/pepsi002.png"onclick="imgSlider('image/pepsi002.png');changeBgColor('#e60c2c')"></li>
               <li><img src="image/pepsi003.png"onclick="imgSlider('image/pepsi003.png');changeBgColor('#1e1e1e')"></li>
           </ul>
           <ul class="sci">
               <li><a href="#"><img src="image/facebook.png"></a></a></li>
               <li><a href="#"><img src="image/instagram.png"></a></a></li>
               <li><a href="#"><img src="image/twitter.png"></a></a></li>
           </ul>
    
    </section>

    <script type="text/javascript">
        function imgSlider(anything){
          document.querySelector('.pepsi').src = anything;
        }
    function changeBgColor(color){
          const sec=document.querySelector('.sec');
           sec.style.background=color;
       }

    </script>


    </body>
</html>
