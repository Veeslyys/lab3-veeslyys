# Отчет по лабороторной работе

# Цель работы
Настройка виртуальных машин с обеспечением сетевого доступа согласно техническому заданию:
    
    Настроить виртуальную машину А с доступом в Интернет
    Настроить виртуальную машину B и обеспечить доступ от А к B
    Настроить виртуальную машину C и организовать доступ:
    из машины А в машину B
    из машины А в машину C
    запретить доступ из машины B в машину C

# Используемые технологии

    Docker - для создания изолированных контейнеров
    Ubuntu Linux - в качестве операционной системы контейнеров
    Mac Terminal - для выполнения команд

# Выполняемые шаги

   Проврека установки Docker
  <img width="359" height="30" alt="Снимок экрана 2025-10-15 в 12 56 03" src="https://github.com/user-attachments/assets/525cb5b8-74fb-49fc-8375-de8f19770eb0" />

    Создание докер сетей
  <img width="1298" height="112" alt="image" src="https://github.com/user-attachments/assets/90026258-36c6-4d69-b0dd-dc0518669de5" />


    Запуск контейнеров
  <img width="1918" height="340" alt="image" src="https://github.com/user-attachments/assets/9c90cb06-db2e-49b8-ba47-48c1a6111aa2" />


   Установка сетевых утилит:
   
        Машина А
        
   <img width="3000" height="1714" alt="image" src="https://github.com/user-attachments/assets/8c0bc026-5d5f-4aec-a3b4-23657444d4a5" />

   <img width="3020" height="1832" alt="image" src="https://github.com/user-attachments/assets/181f8f03-ad30-4e70-b9c9-5061cdb1560f" />

   <img width="3010" height="1690" alt="image" src="https://github.com/user-attachments/assets/041825ad-e4e7-47e6-a104-8035ccecc5ed" />

        Машина B
  <img width="1512" height="643" alt="Снимок экрана 2025-10-15 в 13 09 36" src="https://github.com/user-attachments/assets/dc1dc586-da5b-42a4-88f3-bebcb23f8caa" />

        Машина C
  <img width="1512" height="855" alt="Снимок экрана 2025-10-15 в 13 10 23" src="https://github.com/user-attachments/assets/f6ffa10b-a3ab-4d65-a229-ed94010e41a4" />

  
  
  Проверка доступа в интернет на машине A. Если с ней все нормально, то и с остальными тоже
  <img width="3024" height="646" alt="image" src="https://github.com/user-attachments/assets/f9e071aa-e07b-4bad-ad25-e94856b63fc0" />

  Проверка сетевого доступа между машинами
  
    Машина A c B,C
  <img width="3020" height="526" alt="image" src="https://github.com/user-attachments/assets/c2374df6-cb52-4692-8d97-8e6f97779062" />

    Машина B с A,C
  <img width="1284" height="406" alt="image" src="https://github.com/user-attachments/assets/36398568-d037-4745-b336-63b326e93c22" />

    
    Машина C с A,B
  <img width="964" height="416" alt="image" src="https://github.com/user-attachments/assets/88f807d1-03cf-4567-965d-59ae00f60ae2" />

  На скриншотах видно:
  
        Машина A: успешный ping до B и C
        Машина B: успешный ping до A, неудачный до C
        Машина C: успешный ping до A, неудачный до B

# Вывод
    Лабораторная работа успешно завершена. С помощью Docker создана сетевая инфраструктура, полностью 
    соответствующая техническому заданию. Использование изолированных сетей Docker позволило эффективно 
    управлять доступом между машинами без необходимости настройки сложных firewall правил.
