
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
                Инструкции по подключению, оплате, доступу и работе с системой ЕГДС
              </p>
	</div>
	<!-- Блок ролей участников  -->
        <div class="role-choice">
            <h3 class="role-choice__title">👥 Жителям
            </h3>
           <p class="main__text"> Единая справочная система ЕГДС для жителей: как войти в личный кабинет, управлять доступом, оплачивать услуги и решать частые вопросы
            </p>
	<div class="search-box">
		<form action="/search" method="get" class="search-box__form">
			<input class="search-input" type="text" name="q" placeholder="🔍 Поиск по справке ЕГДС" 
		</form>
	</div>
		<h3 class="role-choice__title"> Управление ЛК жителям</h3>
<p>Здесь Вы найдете инструкции по созданию и редактированию личного кабинета
                      </p>
<div class="role-choice__cards">
    <a href="./login/steps/index.md" target="_self" class="role-choice__card">
        <img src="./images/obschaia.png" alt="Вход в личный кабинет" class="role-choice__image">
        <span class="role-choice__label">Вход в личный кабинет</span>
    </a>
    <a href="./login/steps/editlk/index.md" target="_self" class="role-choice__card">
        <img src="./images/create.png" alt="Как изменить данные в личном кабинете" class="role-choice__image">
        <span class="role-choice__label">Как изменить данные в личном кабинете</span>
    </a>
    </div>
    <h3 class="role-choice__title">Заявка на подключение</h3>
<p>Как подать заявку и необходимые документы
                      </p>
    <div class="role-choice__cards">
    <a href="./login/steps/zayavka/index.md" target="_self" class="role-choice__card">
        <img src="./images/add.png" alt="Заявка на подключение" class="role-choice__image">
        <span class="role-choice__label">Как подать заявку на поключение доступа</span>
    </a>
    <a href="./login/steps/dokuments/index.md" target="_self" class="role-choice__card">
        <img src="./images/approve.png" alt="Какие документы нужны для подключения" class="role-choice__image">
        <span class="role-choice__label">Какие документы нужны для подключения</span>
    </a>
    </div>
    <h3 class="role-choice__title"> Оплата - подробные инструкции</h3>
<p>Тарифы и методы оптаты
                      </p>
  <div class="role-choice__cards">
    <div class="role-choice__cards">
    <a href="../payment/tarif/index.md" class="role-choice__card">
        <img src="./images/summary.png" alt="Где посмотреть доступные тарифы, действующие по адресу" class="role-choice__image">
        <span class="role-choice__label">Где посмотреть доступные тарифы, действующие по адресу</span>
    </a>
    <a href="../payment/pay/index.md" class="role-choice__card">
        <img src="./images/pay.png" alt="Как оплачивать услуги" class="role-choice__image">
        <span class="role-choice__label">Как оплачивать услуги</span>
    </a>
    <a href="../payment/lookmytarif/index.md" class="role-choice__card">
        <img src="./images/data.png" alt="Как посмотреть свой тарифный план и баланс" class="role-choice__image">
        <span class="role-choice__label">Как посмотреть свой тарифный план и баланс</span>
    </a>
    <a href="./login/steps/dokumentsno/index.md" target="_self" class="role-choice__card">
        <img src="./images/status.png" alt="Если забыли указать номер договора при оплате" class="role-choice__image">
        <span class="role-choice__label">Если забыли указать номер договора при оплате</span>
    </a>
    </div>
    </div>
    <h3 class="role-choice__title">Мобильное приложение</h3>
<p>Инструкция по скачиванию, установке и использованию мобильного приложения
                      </p>
                      <div class="role-choice__cards">
    <a href="./mobile/index.md" class="role-choice__card">
        <img src="./images/mobile.png" alt="Мобильное приложение" class="role-choice__image">
        <span class="role-choice__label">Мобильное приложение</span>
    </a>
    </div>
    <h3 class="role-choice__title">Управление шлагбаумом</h3>
<p>Как управлять шлагбаумом с помощью телефона и пульта
                      </p>
   <div class="role-choice__cards">
    <a href="./zakazbrelka/index.md" class="role-choice__card">
        <img src="./images/upravpult.png" alt=" Порядок заказа брелока или метки для проезда" class="role-choice__image">
        <span class="role-choice__label">Порядок заказа брелка</span>
    </a>
    
    <a href="./telef/index.md" class="role-choice__card">
        <img src="./images/mobile.png" alt=" Правила подачи заявок на проезд автотранспорта через телефон class="role-choice__image" width="100">
        <span class="role-choice__label">Правила подачи заявок на проезд автотранспорта через телефон</span>
    </a>
    
    <a href="./pin/index.md" class="role-choice__card">
        <img src="./images/add-car.png" alt=" Правила подачи заявок на проезд автотранспорта через Пин-код class="role-choice__image" width="100">
        <span class="role-choice__label">Правила подачи заявок на проезд автотранспорта через Пин-код</span>
    </a>
    
    <a href="./profile/index.md" class="role-choice__card">
        <img src="./images/spisokavto.png" alt="Ведение списка автомобилей" class="role-choice__image">
        <span class="role-choice__label">Ведение списка автомобилей </span>
    </a>
    <a href="./rules/index.md" class="role-choice__card">
        <img src="./images/jurnal.png" alt="Журнал событий" class="role-choice__image">
        <span class="role-choice__label">Журнал событий</span>
    </a>
</div>

<h3 class="role-choice__title">Помощь и поддержка</h3>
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
<a href="javascript:history.back()" class="btn-back-outline">← Назад</a> [⬆ Наверх](#top)