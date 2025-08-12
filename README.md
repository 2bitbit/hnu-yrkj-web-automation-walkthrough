# HNU-YRKJ-Web自动化-通关攻略
>本文更新于 2025-08-12

## 前言
- reqable 相关事宜建议查看官方文档：https://reqable.com/zh-CN/docs/
- 可以使用 reqable 监听网络请求和响应，并整合为一段长文本提交给大模型，让哈耶克的大模型根据文本内容进行指导。


## Web自动化的实现思路
### 设置 reqable 
- 下载 reqable：https://reqable.com/zh-CN/download/
- 安装根证书：https://reqable.com/zh-CN/docs/getting-started/installation

### 设置 reqable 脚本
- 该脚本的用途：自动捕获在会话更新(Set-Cookie)后的最新Cookie，并将其写入文件。
- 该脚本只针对于特定URL：`*yrkj*i*e*as*` （以便监听到特定的 URL）
- 该脚本内容：
```python
from reqable import *  # 使用Reqable环境自带的接口
from pathlib import Path

OUTPUT_FILE_PATH = Path(cookie.txt所在的路径)
FLAG_FILE_PATH = Path(detect_cookie_flag.tmp所在路径，这是一个用于标记是否已经检测到Cookie的文件（全局变量在Reqable的无状态环境中会重置，故使用文件系统来传递状态。）)

def onResponse(context, response):
    for header_line in response.headers:
        if header_line.lower().startswith("set-cookie:"):
            print(f"✅ 在 {context.url[:80]}... 的响应中检测到 'Set-Cookie'!")
            FLAG_FILE_PATH.touch()  
            break
    return response

def onRequest(context, request):
    if FLAG_FILE_PATH.exists():
        for header_line in request.headers:
            if header_line.lower().startswith("cookie:"):
                cookie_string = header_line.split(":", 1)[1].strip()
                OUTPUT_FILE_PATH.write_text(cookie_string)
                print(f"✅ 将目标Cookie写入文件: {OUTPUT_FILE_PATH}")
                FLAG_FILE_PATH.unlink()
                break
    return request
```

### 抓包
1. 首先关闭🪜
2. 然后我们打开reqable：进行监听->完整走一遍从公众号预约的流程->结束监听，获得请求和响应包。

### 设置常量
这些常量作为配置而存在
```python
# CONSTANTS.py
from pathlib import Path

# 你的 Cookie 会过期，失败时尝试去用reqable的脚本抓一份新的替换进来
COOKIE_STRING = Path(cookie.txt所在的路径).read_text()

# 是否预约今天。如果为False, 则预约明天
IS_TODAY = True  

# 预约时间
BEGIN_TIME, END_TIME = "6:30", "23:59"  这里进行自定义

# 座位号列表，决定了预约座位的优先级
TARGET_SEAT_NO = [根据抓包结果填写, 根据抓包结果填写, 根据抓包结果填写, ...]

USER_AGENT = 根据抓包结果填写

SECRET_KEY = 待定
```

### 主逻辑
我们来寻找 SECRET_KEY：随便找一个包，找到请求头的 Referer 字段，浏览器访问它。打开调试模式，在Sources中找到类似这种东西：
```js
function jsencrypt(a) {
    return stringToHex(des(_0x24fe(abcdefg, hijklm), a, 1, 0))
}
```
我们在Console中输入：`_0x24fe(abcdefg, hijklm)`，得到 SECRET_KEY 的值。

最后，编写脚本，定时运行即可：
```python
import requests
import binascii
from pyDes import des, PAD_PKCS5, ECB
from pathlib import Path
from datetime import datetime, timedelta
from CONSTANTS import *

class SeatBooker:
    """
    育人空间座位预约脚本
    """

    def __init__(self, cookie: str, user_agent: str, secret_key: str):
        self.api_url = 抓包结果中SeatDateHandler.ashx那个URL字符串
        self.secret_key = secret_key
        self.session = requests.Session()
        self.session.headers.update({"User-Agent": user_agent,"Cookie": cookie,
                                     以及其它的SeatDateHandler.ashx对应的请求头（Content-Length不用写）})

    def _encrypt(self, challenge_code):
        """
        用Python复现JS中的DES加密过程
        """
        print(f"   接收到挑战码: {challenge_code}")
        k = des(self.secret_key, ECB, pad=None, padmode=PAD_PKCS5)
        encrypted_data = k.encrypt(challenge_code.encode("utf-8"))
        assert isinstance(encrypted_data, bytes)

        # 将加密后的二进制结果转换为大写的十六进制字符串
        final_code = binascii.hexlify(encrypted_data).upper().decode("utf-8")
        print(f"   计算出最终码: {final_code}")
        return final_code

    def run(self, *, seat_no: str, seat_date: str, datetime_slot: str):
        """
        执行完整的预约流程
        """
        # 1. 获取挑战码 (challenge code)
        print("1. 正在获取挑战码...")
        try:
            response = self.session.post(self.api_url, data={"data_type": "getCode"})
            response.raise_for_status()  # 检查请求是否成功
            response_json = response.json()
            if response_json["code"] != 0:
                print(f"   ❌ 获取挑战码失败: {response_json['msg']}")
                return False
            challenge_code = response_json["data"]
        except Exception as e:
            print(f"   ❌ 请求出错: {e}")
            return False

        # 2. 计算最终提交码 (final code)
        print("2. 正在计算最终提交码...")
        final_code = self._encrypt(challenge_code)

        # 3. 提交预约
        print("3. 正在提交预约请求...")
        payload = {
            "code": final_code,
            "data_type": "seatDate",
            "seatno": seat_no,
            "seatname": seat_no.strip()[-3:],  # 座位名称是座位编号的后三位
            "seatdate": seat_date,
            "datetime": datetime_slot,
        }

        try:
            response = self.session.post(self.api_url, data=payload)
            response.raise_for_status()
            result = response.json()
            if result["code"] == 0:
                print(f"   ✅ 🎉 {result['msg']}!")
                return True
            else:
                print(f"   ❌ 预约失败: {result['msg']}")
                print(f"   服务器返回全文: {result}")
                return False
        except Exception as e:
            print(f"   ❌ 请求出错: {e}")
            return False


def time2minutes(time: str) -> int:
    h, m = map(int, time.strip().split(":"))
    return h * 60 + m


if __name__ == "__main__":
    if IS_TODAY:
        TARGET_DATE = datetime.now().strftime("%Y-%m-%d")
    else:
        TARGET_DATE = (datetime.now() + timedelta(days=1)).strftime("%Y-%m-%d")

    TARGET_DATETIME = f"{time2minutes(BEGIN_TIME)},{time2minutes(END_TIME)}"

    # 开始预约
    print(f"预约目标: 日期[{TARGET_DATE}], 座位[{TARGET_SEAT_NO}], 时间[{TARGET_DATETIME}]")
    booker = SeatBooker(COOKIE_STRING, USER_AGENT, SECRET_KEY)
    for seat_no in TARGET_SEAT_NO:
        if booker.run(seat_no=seat_no, seat_date=TARGET_DATE, datetime_slot=TARGET_DATETIME):
            break
```