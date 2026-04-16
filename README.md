# naaisi-h5
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>你的笑容卡在第几关</title>
<style>
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
        font-family: "PingFang SC", sans-serif;
    }

    body {
        background: linear-gradient(135deg, #f5f9ff, #dceeff);
        padding: 20px;
        color: #333;
    }

    .container {
        max-width: 500px;
        margin: auto;
        background: white;
        border-radius: 20px;
        padding: 30px;
        box-shadow: 0 10px 30px rgba(0,0,0,0.1);
    }

    h1 {
        text-align: center;
        color: #0078d7;
        margin-bottom: 20px;
    }

    .question {
        margin-bottom: 25px;
    }

    .question h3 {
        margin-bottom: 15px;
        font-size: 18px;
    }

    .option {
        display: block;
        margin: 10px 0;
        padding: 12px;
        border: 1px solid #ddd;
        border-radius: 10px;
        cursor: pointer;
        transition: 0.3s;
    }

    .option:hover {
        background: #f0f8ff;
        border-color: #0078d7;
    }

    button {
        width: 100%;
        padding: 14px;
        background: #0078d7;
        color: white;
        border: none;
        border-radius: 12px;
        font-size: 16px;
        cursor: pointer;
        margin-top: 20px;
    }

    .result {
        display: none;
        text-align: center;
    }

    .coupon {
        background: #fff3cd;
        padding: 15px;
        border-radius: 10px;
        margin: 20px 0;
        font-weight: bold;
        color: #d97706;
    }

    a.buy-btn {
        display: inline-block;
        margin-top: 15px;
        padding: 12px 20px;
        background: #28a745;
        color: white;
        text-decoration: none;
        border-radius: 10px;
    }
</style>
</head>
<body>

<div class="container" id="quizPage">
    <h1>你的笑容卡在第几关？</h1>

    <div class="question">
        <h3>1. 你最近牙龈出血频率如何？</h3>
        <label class="option"><input type="radio" name="q1" value="3"> 经常出血</label>
        <label class="option"><input type="radio" name="q1" value="2"> 偶尔出血</label>
        <label class="option"><input type="radio" name="q1" value="1"> 几乎没有</label>
    </div>

    <div class="question">
        <h3>2. 是否存在口气困扰？</h3>
        <label class="option"><input type="radio" name="q2" value="3"> 比较严重</label>
        <label class="option"><input type="radio" name="q2" value="2"> 偶尔有</label>
        <label class="option"><input type="radio" name="q2" value="1"> 没有</label>
    </div>

    <div class="question">
        <h3>3. 是否冷热敏感？</h3>
        <label class="option"><input type="radio" name="q3" value="3"> 非常敏感</label>
        <label class="option"><input type="radio" name="q3" value="2"> 有一点</label>
        <label class="option"><input type="radio" name="q3" value="1"> 完全没有</label>
    </div>

    <button onclick="showResult()">查看我的专属报告</button>
</div>

<div class="container result" id="resultPage">
    <h1>你的笑容健康报告</h1>
    <p id="reportText"></p>

    <div class="coupon">
        专属优惠券：满99减20
    </div>

    <p id="productText"></p>

    <a class="buy-btn" href="https://www.taobao.com" target="_blank">
        立即购买
    </a>
</div>

<script>
function showResult() {
    let q1 = document.querySelector('input[name="q1"]:checked');
    let q2 = document.querySelector('input[name="q2"]:checked');
    let q3 = document.querySelector('input[name="q3"]:checked');

    if (!q1 || !q2 || !q3) {
        alert("请完成所有测试题目");
        return;
    }

    let score = Number(q1.value) + Number(q2.value) + Number(q3.value);

    let reportText = "";
    let productText = "";

    if (score >= 8) {
        reportText = "你的笑容卡在第3关：口腔问题较明显，需要重点护理。";
        productText = "推荐产品：纳爱斯抗敏护龈牙膏 + 清新口气漱口水";
    } else if (score >= 5) {
        reportText = "你的笑容卡在第2关：轻度口腔问题，建议日常修护。";
        productText = "推荐产品：纳爱斯护龈修护牙膏";
    } else {
        reportText = "恭喜你成功通关：你的笑容状态非常健康。";
        productText = "推荐产品：纳爱斯日常亮白护理套装";
    }

    document.getElementById("quizPage").style.display = "none";
    document.getElementById("resultPage").style.display = "block";

    document.getElementById("reportText").innerText = reportText;
    document.getElementById("productText").innerText = productText;
}
</script>

</body>
</html>
