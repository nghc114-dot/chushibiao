<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>《出師表》專題學習網</title>
    <style>
        :root {
            --primary-color: #5d2906; /* 深木色 */
            --bg-color: #f4f1de; /* 宣紙色 */
            --accent-color: #8b0000; /* 硃砂紅 */
            --text-color: #333;
        }

        body {
            font-family: "Microsoft JhengHei", "PingFang TC", serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            line-height: 1.8;
        }

        /* 導航欄 */
        nav {
            background-color: var(--primary-color);
            padding: 1rem;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }

        nav ul {
            list-style: none;
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
        }

        nav li {
            margin: 0 15px;
        }

        nav a {
            color: #fff;
            text-decoration: none;
            font-weight: bold;
            cursor: pointer;
        }

        nav a:hover {
            color: #d4a373;
        }

        /* 內容區塊 */
        .container {
            max-width: 900px;
            margin: 20px auto;
            padding: 40px;
            background: rgba(255, 255, 255, 0.5);
            border: 1px solid #d4a373;
            box-shadow: 0 0 15px rgba(0,0,0,0.05);
        }

        section {
            display: none; /* 預設隱藏所有頁面 */
        }

        section.active {
            display: block; /* 只顯示 active 類別的頁面 */
        }

        h1, h2 {
            color: var(--accent-color);
            border-bottom: 2px solid var(--accent-color);
            padding-bottom: 10px;
        }

        .highlight {
            color: var(--accent-color);
            font-weight: bold;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
        }

        table, th, td {
            border: 1px solid var(--primary-color);
        }

        th, td {
            padding: 12px;
            text-align: left;
        }

        th {
            background-color: #eaddca;
        }

        /* 結構圖樣式 */
        .structure-box {
            border: 2px dashed var(--primary-color);
            padding: 20px;
            background: #fff;
            text-align: center;
        }

        /* 測驗樣式 */
        .quiz-card {
            background: #fff;
            padding: 20px;
            margin-bottom: 20px;
            border-left: 5px solid var(--accent-color);
        }

        button {
            background: var(--primary-color);
            color: white;
            border: none;
            padding: 10px 20px;
            cursor: pointer;
        }
    </style>
</head>
<body>

<nav>
    <ul>
        <li><a onclick="showPage('home')">首頁(背景)</a></li>
        <li><a onclick="showPage('language')">字詞句式</a></li>
        <li><a onclick="showPage('structure')">課文結構</a></li>
        <li><a onclick="showPage('quiz')">自我測驗</a></li>
    </ul>
</nav>

<div class="container">
    
    <section id="home" class="active">
        <h1>《出師表》諸葛亮</h1>
        <h3>【作者生平】</h3>
        <p><strong>諸葛亮（181－234）</strong>，字孔明，號臥龍。三國時期蜀漢丞相，傑出的政治家、軍事家。他以「鞠躬盡瘁，死而後已」的精神，成為中國傳統文化中忠臣與智慧的化身。</p>
        
        <h3>【寫作背景】</h3>
        <p>蜀漢建興五年（西元227年），蜀漢政權在平定南方騷亂後，國力有所恢復。諸葛亮決定北伐中原，興復漢室。在出發前，他擔心後主劉禪年少缺乏經驗，容易受小人蒙蔽，故寫下此表，既是<span class="highlight">交代軍事行動</span>，更是<span class="highlight">叮嚀為政之道</span>。</p>
        
        <h3>【題解】</h3>
        <p>「表」是古代臣下向君主陳述意見的一種文體。內容多為議論與抒情。《出師表》以「誠」字貫穿全文，言詞懇切。</p>
    </section>

    <section id="language">
        <h2>詞解與文言句式</h2>
        <h3>1. 重要詞義辨析</h3>
        <table>
            <tr>
                <th>詞語</th>
                <th>古義（文中義）</th>
                <th>今義</th>
            </tr>
            <tr>
                <td>卑鄙</td>
                <td class="highlight">地位卑微，見識淺陋</td>
                <td>語言行為惡劣、不道德</td>
            </tr>
            <tr>
                <td>感激</td>
                <td class="highlight">感奮激動</td>
                <td>對別人的好意表示謝意</td>
            </tr>
        </table>

        <h3>2. 文言句式</h3>
        <ul>
            <li><strong>倒裝句（介賓後置）：</strong>「受任於敗軍之際」→ 即「於敗軍之際受任」。</li>
            <li><strong>判斷句：</strong>「臣本布衣」→ 判斷身分的陳述。</li>
        </ul>
    </section>

    <section id="structure">
        <h2>課文結構圖</h2>
        <div class="structure-box">
            <p><strong>【開端】</strong> 分析形勢：局勢危急（危急存亡之秋）</p>
            <p>↓</p>
            <p><strong>【核心建議】</strong> 廣開言路、嚴明賞罰、<span class="highlight">親賢遠佞</span></p>
            <p>↓</p>
            <p><strong>【具體安排】</strong> 推薦人才（郭攸之、費禕、董允、向寵等）</p>
            <p>↓</p>
            <p><strong>【情感寄託】</strong> 追述往事：三顧茅廬、白帝城託孤</p>
            <p>↓</p>
            <p><strong>【總結】</strong> 分明職責：臣北伐、君納諫</p>
        </div>
    </section>

    <section id="quiz">
        <h2>課文小測驗</h2>
        <div class="quiz-card">
            <p><strong>1. 「此誠危急存亡之秋也」中的「秋」字是指？</strong></p>
            <input type="radio" name="q1"> 秋天 <br>
            <input type="radio" name="q1"> 季節 <br>
            <input type="radio" name="q1"> <span class="highlight">關鍵時刻</span>
        </div>
        <div class="quiz-card">
            <p><strong>2. 諸葛亮在文中反覆叮嚀後主要做的最重要的一件事是？</strong></p>
            <input type="radio" name="q2"> 努力讀書 <br>
            <input type="radio" name="q2"> 親賢臣，遠小人 <br>
            <input type="radio" name="q2"> 增加稅收
        </div>
        <button onclick="alert('老師提示：答案分別是「關鍵時刻」與「親賢臣，遠小人」。你答對了嗎？')">提交答案</button>
    </section>

</div>

<script>
    function showPage(pageId) {
        // 隱藏所有 section
        const sections = document.querySelectorAll('section');
        sections.forEach(section => {
            section.classList.remove('active');
        });
        
        // 顯示指定的 section
        document.getElementById(pageId).classList.add('active');
        
        // 滾動到頂部
        window.scrollTo(0, 0);
    }
</script>

</body>
</html>
