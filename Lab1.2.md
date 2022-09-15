![background](https://user-images.githubusercontent.com/113623583/190452412-1453188a-839f-47b0-bba6-03fa6d36359f.jpg)
![cargo](https://user-images.githubusercontent.com/113623583/190452418-1b796feb-ecb8-4616-a00e-07931502fabb.png)
![circle](https://user-images.githubusercontent.com/113623583/190452421-9dccdedd-592e-4dea-934b-217d44a81aea.png)
![delta_m1](https://user-images.githubusercontent.com/113623583/190452425-cc432c7c-fe32-4416-a2e1-41b0d636dae0.png)
![delta_m2](https://user-images.githubusercontent.com/113623583/190452427-d43d49e9-97b0-4282-9300-68ca2de95e60.png)
![delta_m3](https://user-images.githubusercontent.com/113623583/190452429-91ebf6fb-f0dd-42bc-afad-94ebf4f751b3.png)
![delta_m4](https://user-images.githubusercontent.com/113623583/190452431-6b9af2bb-bd71-48eb-8910-9e7ac156d04d.png)
![horizontal_ruler_15cm](https://user-images.githubusercontent.com/113623583/190452435-9f2814f8-0367-4466-b768-c971fc348bc0.png)
![horizontal_stand](https://user-images.githubusercontent.com/113623583/190452438-c2699801-aac8-47ec-b0e3-22ce563aa0b8.png)
![photosensor](https://user-images.githubusercontent.com/113623583/190452439-717245a0-196f-4e7e-a139-f2961b024a93.png)
![ruler_50cm](https://user-images.githubusercontent.com/113623583/190452441-386247cc-fc99-4480-9c18-331db35ec47a.png)
![vertical_stand](https://user-images.githubusercontent.com/113623583/190452443-618f8f72-2c3d-48a6-a550-c2a33e13051a.png)
<!DOCTYPE html>
<!-- saved from url=(0045)http://www.physicsleti.ru/VirtualLabs/Atvud/# -->
<html lang="en"><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>****</title>
    <link rel="stylesheet" href="./Atvud_files/style.css">
    <script src="./Atvud_files/bootstrap.bundle.min.js" integrity="sha384-ka7Sk0Gln4gmtz2MlQnikT1wXgYsOg+OMhuP+IlRH9sENBO0LRn5q+8nbTov4+1p" crossorigin="anonymous"></script>
  </head>
  <body>
    <div id="img">
      <div id="alert_msg"></div>
      <div id="thread_top"></div>
      <div id="thread_left"></div>
      <div id="thread_right"></div>
      <a href="popup.html" class="instruction">?</a>
      <div class="cargo" id="cargo_red"></div>
      <div class="cargo" id="cargo_blue"></div>
      <div id="stand"></div>
      <div id="base"></div>
      <div id="ruler"></div>
      <div id="wheel"></div>
      
      <!-- Заводим все объекты + скрипт -->
      
      <div class="stopwatch" id="my-stopwatch"><span>0</span></div>
      
      <button class="button" id="button_start">СТАРТ</button>
      
      <!-- ПРИ НАЖАТИИ НА КНОПКУ START ЗАПУСКАЕТСЯ ФУНКЦИЯ move() В script.js-->
      <button class="button" id="button_reset">СКИДАННЯ</button>
      <!-- ПРИ НАЖАТИИ НА КНОПКУ RESET ЗАПУСКАЕТСЯ ФУНКЦИЯ reset() В script.js-->
      <button class="button" id="button_weight_1">Вантаж1</button>
      <button class="button" id="button_weight_2">Вантаж2</button>
      <button class="button" id="button_weight_3">Вантаж3</button>
      <button class="button" id="button_weight_4">Вантаж4</button>
      <div class="weight" id="weight_1"></div>
      <div class="weight" id="weight_2"></div>
      <div class="weight" id="weight_3"></div>
      <div class="weight" id="weight_4"></div>
      <div id="photosensor"></div>
      <div id="sensor-line"></div>
      <div id="info_stand">
           <div>m1 = m2 = 81.1 г</div>
           <div>Δm1 = 1.4 г</div>
           <div>Δm2 = 2.8 г</div>
           <div>Δm3 = 2.1 г</div>
           <div>Δm4 = 4.3 г</div>
           <div>
             
           </div>

      </div>
<!--        <div id="wheel_ruler"></div>-->

    </div>
    
    <div id="draggable_ruler"></div>
    <div id="instruction_stand"></div>

    <div id="popup" class="popup">
      
      <div class="popup_body">
        
        <div class="popup_content">
          <span class="etu_logo"></span>
          <a href="/#" class="popup_close">X</a>
         <h1> <div class="popup_title">ІНСТРУКЦІЯ</div></h1>
          <div class="popup_text">
            
            Перед початком роботи необхідно вибрати один або два перевантаження та натиснути кнопку «СТАРТ»
            При цьому запуститься таймер у верхньому лівому кутку. <br>
            Таймер зупиниться, коли вантаж пройде лінію фотодатчика. <br>
            Для зміни перевантажень та повернення вантажів у початкове положення потрібно натиснути кнопку «СКИДАННЯ».<br>
            
             Для вимірювання радіуса диска і початкового положення вантажу скористайтеся лінійкою, що перетягується, яка знаходиться над кнопкою «СКИДАННЯ».
          </div>
        </div>

      </div>
    </div>

    <script src="./Atvud_files/script.js"></script>
  

</body></html>
