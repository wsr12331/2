# 2
模拟
#generate_virtual_data.py
import random
import pandas as pd

FRAUD_TEMPLATES = [
    "你好，我是北京市公安局的，你的身份证被冒用涉嫌洗钱，请配合调查将资金转入安全账户。",
    "您的快递在运输途中丢失，请点击链接申请双倍赔偿 http://fake.com",
    "招聘刷单员，日结300元，无需押金，适合宝妈学生，联系QQ123456",
    "无抵押贷款，秒到账，额度最高50万，请先交保证金。",
    "我是淘宝客服，您购买的商品因质量问题需要召回，请添加QQ办理退款手续。",
    "恭喜您获得30万授信额度，手续费仅需2%，速联系客服。",
    "内部消息，某平台有漏洞，跟着导师买彩票包赢。",
    "您的手机号将被停机，因为名下号码发送大量诈骗短信，请按9转人工协助处理。",
    "我是京东客服，您购买的商品因质量问题需要召回，请添加微信办理退款手续。",
    "您的包裹已滞留，请点击链接重新预约派送 http://fake.com",
    "招聘抖音点赞员，日薪200-500元，一单一结，联系QQ123456",
    "您的信用良好，可申请低息贷款，点击链接办理 http://fake.com",
    "我是拼多多客服，您购买的商品因质量问题需要召回，请添加企业微信办理退款手续。",
    "您的手机号将被销号，因为名下号码发送大量诈骗短信，请按9转人工协助处理。",
    "内部消息，某平台有漏洞，跟着导师买虚拟币包赢。",
]

REPLACEMENTS = {
    "公安局": ["公安局", "公安分局", "刑侦大队", "警察局"],
    "身份证": ["身份证", "银行卡", "社保卡", "护照"],
    "洗钱": ["洗钱", "诈骗", "非法集资", "毒品交易"],
    "安全账户": ["安全账户", "监管账户", "指定账户", "官方账户"],
    "快递": ["快递", "包裹", "物流件", "快件"],
    "理赔": ["理赔", "退款", "赔偿", "补偿"],
    "刷单": ["刷单", "点赞", "关注", "投票"],
    "淘宝客服": ["淘宝客服", "京东客服", "拼多多客服", "抖音客服"],
    "日结300元": ["日结300元", "一单50-100元", "日薪200-500元", "秒到账"],
    "保证金": ["保证金", "手续费", "解冻费", "工本费"],
    "授信额度": ["授信额度", "借款额度", "备用金", "贷款资格"],
    "彩票": ["彩票", "股票", "虚拟币", "外汇"],
    "停机": ["停机", "销号", "列入黑名单", "限制使用"],
}

def generate_fraud_sms():
    """随机生成一条诈骗短信（带变种）"""
    base = random.choice(FRAUD_TEMPLATES)
    for orig, opts in REPLACEMENTS.items():
        if orig in base:
            base = base.replace(orig, random.choice(opts), 1)
    return base

NORMAL_TEMPLATES = [
    "您的快递已到达菜鸟驿站，请凭取件码{}取件。",
    "【{}银行】您尾号{}的储蓄卡转入工资{}元，余额{}元。",
    "本周六公司团建，请大家早上8点在门口集合。",
    "天气预报：明天{}{}，出门记得带伞。",
    "您的手机话费余额不足，请及时充值。",
    "【学校通知】请各位家长明天下午3点参加家长会。",
    "您有一个包裹已存放至智能快递柜，请及时取件。",
    "【医保】您的医保账户本月有新的入账记录。",
    "好友验证：我是{}，通过一下。",
    "【会议提醒】部门例会将于周二上午10点召开，请准时参加。",
    "尊敬的用户，您的宽带将于{}到期，请及时续费。",
    "您预约的{}于{}开始，请提前到场。",
    "您的订单{}已发货，运单号：{}。",
    "【系统通知】您的密码已修改，若非本人操作请立即联系客服。",
    "您有{}条未读消息，请登录查看。",
    "【验证码】您的验证码是{}，5分钟内有效。",
]


BANKS = ["工商", "建设", "农业", "中国", "招商", "交通"]
CITIES = ["小雨", "多云", "晴", "阴", "阵雨"]
NAMES = ["张三", "李四", "王芳", "刘强", "陈丽", "赵伟", "周敏", "吴刚"]
SERVICES = ["体检", "维修", "美容", "咨询", "面试"]
TIMES = [f"{i}日{random.randint(9,17)}时" for i in range(1,29)]

def generate_normal_sms():
    """随机生成一条正常短信"""
    tpl = random.choice(NORMAL_TEMPLATES)
    if "取件码" in tpl:
        return tpl.format(random.randint(100000, 999999))
    elif "银行" in tpl and "尾号" in tpl:
        bank = random.choice(BANKS)
        tail = random.randint(1000, 9999)
        amount = random.randint(100, 50000)
        balance = random.randint(amount, 100000)
        return tpl.format(bank, tail, amount, balance)
    elif "天气预报" in tpl:
        city = random.choice(CITIES)
        temp = random.randint(-5, 35)
        return tpl.format(city, f"{temp}℃")
    elif "好友验证" in tpl:
        return tpl.format(random.choice(NAMES))
    elif "宽带将于" in tpl:
        month = random.randint(1, 12)
        return tpl.format(f"{month}月底")
    elif "您预约的" in tpl:
        service = random.choice(SERVICES)
        time = random.choice(TIMES)
        return tpl.format(service, time)
    elif "订单" in tpl and "运单号" in tpl:
        order_id = f"ORDER{random.randint(100000, 999999)}"
        tracking = f"SF{random.randint(1000000000, 9999999999)}"
        return tpl.format(order_id, tracking)
    elif "验证码" in tpl:
        return tpl.format(random.randint(100000, 999999))
    elif "未读消息" in tpl:
        return tpl.format(random.randint(1, 99))
    else:
        return tpl

def generate_dataset(num_fraud=1000, num_normal=1000, output_file="virtual_sms_data.csv"):
    """
    生成虚拟数据集
    num_fraud: 诈骗短信数量
    num_normal: 正常短信数量
    output_file: 输出CSV文件名
    """
    data = []
    # 生成诈骗短信（标签=1）
    for _ in range(num_fraud):
        sms = generate_fraud_sms()
        data.append({"短信内容": sms, "标签": 1})
    # 生成正常短信（标签=0）
    for _ in range(num_normal):
        sms = generate_normal_sms()
        data.append({"短信内容": sms, "标签": 0})
    # 打乱顺序
    random.shuffle(data)
    df = pd.DataFrame(data)
    df.to_csv(output_file, index=False, encoding="utf-8-sig")
    print(f"✅ 数据集已生成：{output_file}")
    print(f"   诈骗短信: {num_fraud} 条，正常短信: {num_normal} 条")
    print(f"   总计: {len(df)} 条")
    return df

# ======================= 4. 主程序 =======================
if __name__ == "__main__":
    # 可调整数量
    generate_dataset(num_fraud=1000, num_normal=1000, output_file="virtual_sms_data.csv")
