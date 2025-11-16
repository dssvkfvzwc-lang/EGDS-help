
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap" rel="stylesheet">

<style>
 /* ====== БАЗА СТРАНИЦЫ ====== */
.body {
    margin: 0;
    font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    color: #2B2B2B;
}

.container {
    background: radial-gradient(circle at 20% 20%, rgba(47,128,237,0.08) 0%, rgba(255,255,255,0) 60%),
                linear-gradient(180deg, #F8FAFD 0%, #FFFFFF 100%);
    max-width: 900px;
    font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    color: #2B2B2B;
    margin: 0 auto;
    padding: 40px 20px;
}

 /* ====== Первый блок ====== */
.main {
    text-align: center;
      margin: 0 auto;
}

.main__logo {
    width: 50px;
    max-width: 100%;
    height: auto;
    display: block;
    filter: drop-shadow(0 16px 32px rgba(47,128,237,0.18));
    margin: 0 auto;
}

.main__title {
    font-size: 32px;
    font-weight: 600;
    line-height: 1.2;
    color: #1E3A8A;
    margin: 16px 0 16px;
}

.main__text {
    font-size: 17px;
    line-height: 1.5;
    color: #4B5563;
    font-weight: 400;
    margin: 0 auto 32px;
    max-width: 520px;
}

/* Форма поиска (промежуточный блок) */
.search-box {
    width: 100%;
    margin: 40px auto;
    display: flex;
    justify-content: center; /* центрирует форму по горизонтали */
  }

.search-box__form {
    width: 100%;
    max-width: 500px; /* ограничиваем ширину строки */
}

.search-input {
    width: 100%;
    padding: 12px 16px;
    font-size: 16px;
    border: 1px solid #d1d5db;
    border-radius: 12px;
    box-shadow: 0 3px 10px rgba(0,0,0,0.05);
    outline: none;
    transition: all 0.2s ease;
  }

  .search-input:focus {
    border-color: #2F80ED;
    box-shadow: 0 0 0 3px rgba(47,128,237,0.2);
  }

/* ====== Блок выбора категории жителя дома (Второй блок) ====== */
.role-choice {
    text-align: center;
    margin: 0 auto;
    padding: 20px 0 20px 0;
}

.role-choice__title {
    font-size: 25px;
    font-weight: 600;
    line-height: 1.2;
    color: #1E3A8A;
    margin: 20px 0 18px;
    padding-top: 20px;
}

/* ====== Grid с карточками ====== */
.role-choice__cards {
    display: grid;
    grid-template-columns: 1fr;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    width: 100%;
    max-width: 1000px;
    margin: 0 auto;
    padding-top: 15px;
    justify-items: center;             /* чтобы карточка центрировалась, если колонка широкая */
    justify-content: center;
    box-sizing: border-box;
}

.role-choice__card {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;

    width: 100%;

    background: #FFFFFF;
    border-radius: 24px;
    text-decoration: none;
    color: #2B2B2B;
    font-weight: 600;
    font-size: 16px;
    line-height: 1.4;
    box-shadow: 0 3px 10px rgba(0,0,0,0.05);
    transition: all 0.25s ease;
}

.role-choice__card:hover{
    transform: translateY(-4px);
    box-shadow: 0 10px 24px rgba(47,128,237,0.2);
    color: #2F80ED;
}


.role-choice__image {
    width: 100px;
    height: 100px;
    margin-top: 10px;
    object-fit: contain;
    margin-bottom: 8px;
    flex-shrink: 0;
    }

.role-choice__label {
        display: block;
        padding-bottom: 10px;
        font-size: 20px;
        font-weight: 600;
        color: inherit;
    }


/* ====== Блок информации - 3ий блок ====== */

.info {
    text-align: center;
    margin: 0 auto;
    padding: 20px 0 20px 0;
}

.info__title {
    font-size: 25px;
    font-weight: 600;
    line-height: 1.2;
    color: #1E3A8A;
    margin: 20px 0 18px;
    padding-top: 20px;
    
}

.info__cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    width: 100%;
    max-width: 1000px;
    margin: 0 auto;
    padding-top: 15px;
    justify-items: center;             /* чтобы карточка центрировалась, если колонка широкая */
    justify-content: center;
    box-sizing: border-box;
}

.info__card {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;

    width: 100%;

    background: #FFFFFF;
    border-radius: 24px;
    text-decoration: none;
    color: #2B2B2B;
    font-weight: 600;
    font-size: 16px;
    line-height: 1.4;
    box-shadow: 0 3px 10px rgba(0,0,0,0.05);
    transition: all 0.25s ease;
}

.info__card:hover{
    transform: translateY(-4px);
    box-shadow: 0 10px 24px rgba(47,128,237,0.2);
    color: #2F80ED;
}

.info__image {
    width: 100px;
    height: 100px;
    margin-top: 10px;
    object-fit: contain;
    margin-bottom: 8px;
    flex-shrink: 0;
    }

.info__label {
    display: block;
    padding-bottom: 10px;
    font-size: 20px;
    font-weight: 600;
    color: inherit;
}
</style>

<div class=body>
    <div class="container">
    <!-- Блок Вводной информация -->
        <div class="main">
            <img src="./images/logo.png" alt="ЕГДС: помощь и справка" class="main__logo">
            <h2 class="main__title">Справочный центр ЕГДС</h2>
            <p class="main__text">
                В данном разделе представлена инструкция по управлению списком автомобилей в системе ЕГДС
              </p>
	</div>

# Ведение списка автомобилей

Раздел **«Автомобили»** в Личном кабинете позволяет добавлять, изменять и удалять автомобили, имеющие право на проезд через шлагбаум или ворота, подключённые к системе ЕГДС.

---


## 🚗 Где управлять автомобилями

Вы можете управлять списком автомобилей:

- Через **Личный кабинет** на сайте [https://client.egdsk.ru](https://client.egdsk.ru).  
- Через **мобильное приложение ЕГДС**, раздел **«Профиль → Автомобили»**.

---

## ➕ Добавление автомобиля

1. Войдите в **Личный кабинет**.  
2. Перейдите в раздел **Мой профиль → Автомобили**.  
3. Нажмите **«Добавить автомобиль»**.  
4. Введите данные:
   - **Государственный номер** (в формате А123ВС777).  
   - **Марка / модель автомобиля**.  
   - При необходимости добавьте **комментарий**.  
5. Сохраните изменения.

> ⚠️ Номер автомобиля должен быть введён **строго в формате ГИБДД**, без пробелов и лишних символов.

После добавления автомобиль автоматически отправляется на **проверку администратору** или в управляющую компанию.

---

## ✏️ Изменение данных автомобиля

1. Откройте раздел **Автомобили**.  
2. Найдите нужную запись.  
3. Нажмите **«Редактировать»**.  
4. Внесите необходимые изменения и сохраните.  

Изменения вступят в силу после проверки и подтверждения администратором объекта.

---

## 🗑 Удаление автомобиля

1. Перейдите в **Автомобили → Список**.  
2. Выберите автомобиль, который нужно удалить.  
3. Нажмите **«Удалить»**.  
4. Подтвердите действие.  

После удаления автомобиль теряет доступ к шлагбауму.

---

## ⚙️ Ограничения

- Максимальное количество автомобилей определяется **лимитом**, установленным для помещения.  
- Если лимит превышен, добавление нового автомобиля будет недоступно.  
- В разделе **«Лимиты»** можно узнать текущее количество зарегистрированных машин.

---

## 🧩 Советы

- При смене автомобиля не забудьте удалить старый номер и добавить новый.  
- Если вы продали машину, удалите её из списка, чтобы новые владельцы не могли пользоваться вашим доступом.  
- Для корпоративных парковок рекомендуется указывать контактное лицо, ответственное за доступ.

---

## 📞 Поддержка

Если автомобиль не отображается в списке или не открывает шлагбаум:
- Позвоните в службу поддержки: **8 (495) 797-96-83**  
- Или напишите на [support@egdsk.ru](mailto:support@egdsk.ru)

<a href="javascript:history.back()" class="btn-back-outline">← Назад</a> [⬆ Наверх](#top)