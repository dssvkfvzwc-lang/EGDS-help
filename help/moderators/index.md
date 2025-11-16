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
    width:100%;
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


<div class="body">
  <div class="container">
    <div class="main">
      <img src="./images/logo.png" alt="ЕГДС: помощь и справка" class="main__logo">
      <h1 class="main__title">Справочный центр ЕГДС</h1>
      <p class="main__text">
        Инструкции и справка для старших по дому и модераторов ЕГДС
      </p>
    </div>

    <div class="search-box">
      <form action="/search" method="get" class="search-box__form">
        <input class="search-input" type="text" name="q" placeholder="🔍 Поиск по справке ЕГДС">
      </form>
    </div>

   <div class="main">
   <!-- Клиент -->
    <h2 class="info__title">Личный кабинет модератора</h2>
    <p class="section-desc">Работа с учетными записями модераторов, условиями обслуживания и договорными отношениями с ЕГДС.</p>
    <div class="role-choice__cards">
      <a href="./login/index.md" class="role-choice__card">
        <img src="./images/interface.png" alt="ЛК Модератора" class="role-choice__image">
        <span class="role-choice__label">ЛК Модератора</span>
      </a>
       </div>
         <h2 class="info__title">Раздел "Клиент"</h2>
    <p class="section-desc">Работа с учетными записями модераторов, условиями обслуживания и договорными отношениями с ЕГДС.</p>
    <div class="role-choice__cards">
      <a href="./limits/index.md" class="role-choice__card">
        <img src="./images/permissions.png" alt="Ограничения" class="role-choice__image">
        <span class="role-choice__label">Ограничения</span>
      </a>
      <a href="./offer/index.md" class="role-choice__card">
        <img src="./images/summary.png" alt="Оферта" class="role-choice__image">
        <span class="role-choice__label">Оферта</span>
      </a>
       <a href="./roles/index.md" class="role-choice__card">
        <img src="./images/roles.png" alt="Какие роли и права существуют" class="role-choice__image">
        <span class="role-choice__label">Какие роли и права существуют</span>
      </a>
    </div>

    <!-- Объект -->
    <h2 class="info__title">Раздел "Объект"</h2>
    <p class="section-desc">Настройки территории, зданий, барьеров и сервисов, обеспечивающих доступ и безопасность.</p>
    <div class="role-choice__cards">
      <a href="./buildings/index.md" class="role-choice__card">
        <img src="./images/data.png" alt="Здания и помещения" class="role-choice__image">
        <span class="role-choice__label">Здания и помещения</span>
      </a>
      <a href="./gate/add-car/index.md" class="role-choice__card">
        <img src="./images/gate.png" alt="Барьеры" class="role-choice__image">
      
        <span class="role-choice__label">Барьеры</span>
      </a>
      <a href="./sektors/index.md" class="role-choice__card">
        <img src="./images/spisokavto.png" alt="Секторы" class="role-choice__image">
        <span class="role-choice__label">Секторы</span>
      </a>
      <a href="./services/index.md" class="role-choice__card">
        <img src="./images/roles.png" alt="Сервисы" class="role-choice__image">
        <span class="role-choice__label">Сервисы</span>
      </a>
      <a href="./identifiers/index.md" class="role-choice__card">
        <img src="./images/process.png" alt="Идентификаторы" class="role-choice__image">
        <span class="role-choice__label">Идентификаторы</span>
      </a>
    </div>

    <!-- Журналы -->
    <h2 class="info__title">Раздел "Журналы"</h2>
    <p class="section-desc">Оперативный журнал работы системы: события, заявки, изменения и контроль нарушений.</p>
    <div class="role-choice__cards">
      <a href="./journal/sobitia/index.md" class="role-choice__card">
        <img src="./images/logs.png" alt="События" class="role-choice__image">
        <span class="role-choice__label">События</span>
      </a>
      <a href="./journal/zayavki/index.md" class="role-choice__card">
        <img src="./images/create.png" alt="Заявки" class="role-choice__image">
        <span class="role-choice__label">Заявки</span>
      </a>
      <a href="./journal/izmen/index.md" class="role-choice__card">
        <img src="./images/update.png" alt="Изменения" class="role-choice__image">
        <span class="role-choice__label">Изменения</span>
      </a>
      <a href="./journal/narush/index.md" class="role-choice__card">
        <img src="./images/remove.png" alt="Нарушения" class="role-choice__image">
        <span class="role-choice__label">Нарушения</span>
      </a>
      <a href="./journal/inventar/index.md" class="role-choice__card">
        <img src="./images/data.png" alt="Инвентаризация" class="role-choice__image">
        <span class="role-choice__label">Инвентаризация</span>
      </a>
    </div>

    <!-- Статистика -->
    <h2 class="info__title">Раздел "Статистика"</h2>
    <p class="section-desc">Аналитика по проездам, автомобилям и активности жителей для управленческих решений.</p>
    <div class="role-choice__cards">
      <a href="./gate/logs/index.md" class="role-choice__card">
        <img src="./images/logs.png" alt="Статистика проездов" class="role-choice__image">
        <span class="role-choice__label">Статистика проездов</span>
      </a>
      <a href="./reports/summary/index.md" class="role-choice__card">
        <img src="./images/summary.png" alt="Сводный отчет" class="role-choice__image">
        <span class="role-choice__label">Сводный отчет</span>
      </a>
      <a href="./cars/index.md" class="role-choice__card">
        <img src="./images/add-car.png" alt="Автомобили на территории" class="role-choice__image">
        <span class="role-choice__label">Автомобили на территории</span>
      </a>
      <a href="./cars/guests/index.md" class="role-choice__card">
        <img src="./images/approve.png" alt="Пребывание гостевых автомобилей" class="role-choice__image">
        <span class="role-choice__label">Пребывание гостевых автомобилей на территории</span>
      </a>
      <a href="./reports/zayavjil/index.md" class="role-choice__card">
        <img src="./images/payments.png" alt="Заявки жильцов" class="role-choice__image">
        <span class="role-choice__label">Заявки жильцов</span>
      </a>
    </div>

    <!-- Поддержка -->
    <h2 class="info__title">Раздел "Поддержка"</h2>
    <p class="section-desc">Коммуникация с ЕГДС: запросы, история взаимодействий и контактная информация.</p>
    <div class="role-choice__cards">
      <a href="./support/requests/index.md" class="role-choice__card">
        <img src="./images/jurnal.png" alt="Запросы" class="role-choice__image">
        <span class="role-choice__label">Запросы</span>
      </a>
      <a href="./support/archive/index.md" class="role-choice__card">
        <img src="./images/export.png" alt="Архив" class="role-choice__image">
        <span class="role-choice__label">Архив</span>
      </a>
      <a href="./support/contacts/index.md" class="role-choice__card">
        <img src="./images/profile.png" alt="Контакты поддержки" class="role-choice__image">
        <span class="role-choice__label">Контакты поддержки</span>
      </a>
    </div>

    <!-- АРМ -->
    <h2 class="info__title">Раздел "АРМ"</h2>
    <p class="section-desc">Инструменты оперативного контроля работы системы для диспетчеров и администраторов.</p>
    <div class="role-choice__cards">
      <a href="./arm/index.md" class="role-choice__card">
        <img src="./images/data.png" alt="Контроль работы" class="role-choice__image">
        <span class="role-choice__label">Контроль работы</span>
      </a>
    </div>
      <!-- Частые вопросы -->
    <h2 class="info__title">Дополнительно</h2>
    <p class="section-desc"></p>
    <div class="role-choice__cards">
      <a href="./gate/approve/index.md" class="role-choice__card">
        <img src="./images/approve.png" alt="Как одобрить заявку на гостевой доступ" class="role-choice__image">
        <span class="role-choice__label">Как одобрить заявку на гостевой доступ</span>
      </a>
      <a href="./gate/block/index.md" class="role-choice__card">
        <img src="./images/block.png" alt="Как отключить доступ к шлагбауму" class="role-choice__image">
        <span class="role-choice__label">Как отключить доступ к шлагбауму</span>
      </a>
      <a href="./poisk/index.md" class="role-choice__card">
        <img src="./images/data.png" alt="Поиск по ЛК Модератора" class="role-choice__image">
        <span class="role-choice__label">Поиск по ЛК Модератора</span>
      </a>
          <a href="./poiskavto/index.md" class="role-choice__card">
        <img src="./images/add-car.png" alt="Расширенный поиск автомобиля" class="role-choice__image">
        <span class="role-choice__label">Расширенный поиск автомобиля</span>
      </a>
    </div>
     <h2 class="info__title">Помощь и поддержка</h2>
<p>Как связаться с поддержкой, ответы на частые вопросы
                      </p>
<div class="info__cards">
    <a href="../support/index.md" class="info__card">
        <img src="./images/moderators.png" alt="Как связаться с технической поддержкой" class="info__image">
        <span class="info__label">Как связаться с технической поддержкой</span>
    </a>
    <a href="../faq/index.md" class="info__card">
        <img src="./images/faq.png" alt="Частые вопросы и ситуации" class="info__image">
        <span class="info__label">Частые вопросы и ситуации</span>
    </a>
</div>
  </div>
</div>

---

<a href="javascript:history.back()" class="btn-back-outline">← Назад</a> [⬆ Наверх](#top)
