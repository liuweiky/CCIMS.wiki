# 程序设计基础课程设计——CCIMS报告

指导老师：**吕帅**

| 姓名 | 学号 | 教学号 | 所占比例 | 自评成绩 | 成绩评定 |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 刘  威 | 21160538 | 51160923 | ？% | A | ？| 
| 王泽霖 | 21160237 | 32160722 | ？% | A | ？| 
| 陆子旭 | 21160439 | 51160420 | ？% | A | ？| 
## 1. 任务分工

## 2. 算法设计与分析
* 基于题目要求，我们创建了3个表来维护系统。在其中，一个表用于存储每次的消费记录；一个表用于存储用户信息；一个表用于存储商户信息。在外存中，用json存储数据，在内存中用链表实现。并利用qt库实现简单界面。
* 在界面上，通过父子窗口实现界面的切换；并利用qt的信号槽机制，达成各类事件，如点击按钮、计算时间、刷新数据等功能的实现；同样的，对qt原有控件进行了延伸拓展，通过指针组合自带控件，使其更方便的为本题所用；进一步的，通过对输入窗口的限制输入，有效减少了非法输入的存在，简化了程序的编写与维护。
* 在读取数据上，利用json简洁和清晰的层次结构，易于人阅读和编写，同时也易于机器解析和生成，从而有效地提升了效率。在面对上万数据处理时，通过另开读取线程的方式，缓减ui界面的运行压力。
* 在数据处理上，严格判断了相关数据的条件，基于链表，进行了整体的数据排序与筛选。其中三个表的存储模式，在数据冗余和处理时间上达成了较好的平衡，提高了程序的可靠性。对关键事件的处理上，用嵌套的判断语句严格判断与执行，保证了程序的可靠性。

## 3. 函数原型表
| 函数名 | 功能 |
|:-:|:-:|
| bool ReadInf(string filename); | 读入整个信息表文件 |
| bool WriteInf(string filename, Information *info_list = NULL); | 写出指定信息表文件 |
| void InsertInf(Information* tempinf); | 插入单个信息节点到信息表 |
| void DeleteInf(Information* tempinf); | 删除单个信息节点 |
| int GetTotalCanteenConsumptionByDay(int year, int month, int day,int num); | 获取当日食堂消费额 |
| int GetTotalCanteenAndMarketConsumptionByDay(int year, int month, int day,int num); | 获取当日食堂和超市消费额 |
| User* GetUserByNum(int num); | 通过卡号获取用户指针 |
| Shop* GetShopByNum(int num); | 通过卡号获取商户指针 |
| int NewTransaction(int onum, int inum, int mon); | 新建消费交易记录，先减少onum的余额，增加inum的余额（可选），并生成流水号、info，插入到表，更新user.json、info.json，返回是否交易成功，money要乘以100 |
| bool NewRefund(Information* tempinf); | 撤销某条交易信息 |
| int NewSubsidy(User* u); | 新建补贴交易 |
| bool NewRecharge(int num, int money); | 新建充值记录 |
| string GenerateTag(int onum, int inum, int mon); | 根据当前时间生成流水号，money要乘以100 |
| string GenerateTag(int year, int month, int day, int hour, int min, int sec, int onum, int inum, int mon); | 手动生成流水号，money要乘以100 |
| Information* BuildInfo(int onum, int inum, int mon); | 以当前时间快速构建Info节点 |
| Information* BuildInfo(int year, int month, int day, int hour,  int min, int sec, int onum, int inum, int mon); | 指定时间快速构建Info节点 |
| void SearchNumber(int id);   | 根据卡号输出信息 |
| void SearchTime(int startdate, int startime, int finishdate, int finishtime);  | 根据时间输出信息 |
| Information* SearchInfoByInum (int inum = 0, unsigned long start_date_num = 0, unsigned int start_time_num = 0 , unsigned long finish_date_num = 99999999, unsigned int finish_time_num = 9999 ); | 默认返回所有补贴信息 |
| Information* SearchInfoByOnum (int onum = 2, unsigned long start_date_num = 0, unsigned int start_time_num = 0 , unsigned long finish_date_num = 99999999, unsigned int finish_time_num = 9999 ); | 默认返回所有补贴信息 |
| bool CheckPassword(string password); | 校验密码 |
| int GetProfitByShopNum(int num); | 获取店铺总盈利 |

## 4. 自定义结构体和常量名
* struct_funcs.h
```c++
struct Information          //交易信息表结点
{
    std::string  tag;       //流水号
    unsigned int year;      //年
    unsigned int month;     //月
    unsigned int day;       //日
    unsigned int hour;      //时
    unsigned int minute;    //分
    unsigned int second;    //秒
    unsigned int Onumber;   //出账卡号
    unsigned int Inumber;   //收账卡号
    unsigned int money;     //交易额
    Information* next;      //下个结点
    
    static void CopyOneInfo(const Information* src,Information* dst);   //复制信息
    static QString InfoToMoneyStr(Information* one_info);   //提取信息日期
    static QDateTime InfoToDateTime(Information* one_info); //提取信息金钱
};
```

```c++
struct Shop                 //店铺表结点
{
    int         number;     //卡号
    QString     name;       //用户名
    std::string password;   //密码
    Shop*       next;       //下个结点
};
```

```c++
struct User                 //用户表结点
{
    int         number;     //卡号
    QString     name;       //用户名
    std::string password;   //密码
    int         balance;    //余额
    int         coupon;     //劵
    User*       next;       //下个结点
};
```

* ccims.cpp
```c++
//自定义常量
const string CCMIS::BACKBUTTON_PICTURE_NAME = "BackButton.png";

const string CCMIS::OUT_FILE_NAME   = "user.csv";
const string CCMIS::USER_FILE_NAME  = "user.json";
const string CCMIS::SHOP_FILE_NAME  = "shop.json";
const string CCMIS::INFO_FILE_NAME  = "info.json";

const string CCMIS::JSON_KEY_NUMBER  = "number";
const string CCMIS::JSON_KEY_NAME  = "name";
const string CCMIS::JSON_KEY_PASSWORD  = "password";
const string CCMIS::JSON_KEY_BALANCE  = "balance";
const string CCMIS::JSON_KEY_COUPON  = "coupon";

const string CCMIS::JSON_KEY_TAG = "tag";
const string CCMIS::JSON_KEY_YEAR = "year";
const string CCMIS::JSON_KEY_MONTH = "month";
const string CCMIS::JSON_KEY_DAY = "day";
const string CCMIS::JSON_KEY_HOUR = "hour";
const string CCMIS::JSON_KEY_MINUTE = "minute";
const string CCMIS::JSON_KEY_SECOND = "second";
const string CCMIS::JSON_KEY_ONUMBER = "onumber";
const string CCMIS::JSON_KEY_INUMBER = "inumber";
const string CCMIS::JSON_KEY_MONEY = "money";

const int CCMIS::SUPERUSER_BEGIN = 0;
const int CCMIS::SUPERUSER_END = 999;
const int CCMIS::SHOP_CANTEEN_BEGIN = 1101;
const int CCMIS::SHOP_CANTEEN_END = 1999;
const int CCMIS::SHOP_MARKET_BEGIN = 2101;
const int CCMIS::SHOP_MARKET_END = 2999;
const int CCMIS::SHOP_BATH_BEGIN = 3101;
const int CCMIS::SHOP_BATH_END = 3999;
const int CCMIS::SHOP_BEGIN = 1000;
const int CCMIS::SHOP_END = 3999;
const int CCMIS::USER_TEA_EMP_BEGIN = 5000;
const int CCMIS::USER_TEA_EMP_END = 6999;
const int CCMIS::USER_BEGIN = 4000;
const int CCMIS::USER_END = 6999;

const int CCMIS::MESSAGE_TRANSACTION_SUCCESS = 0;
const int CCMIS::MESSAGE_TRANSACTION_NO_USER = -1;
const int CCMIS::MESSAGE_TRANSACTION_NO_SHOP = -2;
const int CCMIS::MESSAGE_TRANSACTION_OVERFLOW = -3;
const int CCMIS::MESSAGE_TRANSACTION_BALANCE_NOT_ENOUGH = -4;
const int CCMIS::MESSAGE_TRANSACTION_MONEY_LOWER_THAN_ZERO = -5;
const int CCMIS::MESSAGE_TRANSACTION_UNKNOWN = -6;

const int CCMIS::GROUP_SUPERUSER = 0;
const int CCMIS::GROUP_CANTEEN = 1;
const int CCMIS::GROUP_MARKET = 2;
const int CCMIS::GROUP_BATH = 3;

const int CCMIS::THREAD_TYPE_R_INFO = -1;
const int CCMIS::THREAD_TYPE_R_SHOP = -2;
const int CCMIS::THREAD_TYPE_R_USER = -3;

const int CCMIS::THREAD_TYPE_W_INFO = 1;
const int CCMIS::THREAD_TYPE_W_SHOP = 2;
const int CCMIS::THREAD_TYPE_W_USER = 3;
```
## 5. 程序代码与注释
### 1. 界面代码示例
* mainwindow.h
```c++
//qt库的基本运用
namespace Ui {
class MainWindow;
}

class MainWindow : public QMainWindow
{
    Q_OBJECT

public:
    explicit MainWindow(QWidget *parent = 0);
    ~MainWindow();

//信号，用于产生相关事件
public slots:
    void time_dispose();
    void on_pushButton_clicked();

protected:
    void closeEvent(QCloseEvent *event) override;

private:
    Ui::MainWindow *ui;
    CCMIS* mCCMIS;
};
```
* mainwindow.cpp
```c++
MainWindow::MainWindow(QWidget *parent) :
    QMainWindow(parent),
    ui(new Ui::MainWindow)
{
    ui->setupUi(this);

    mCCMIS = new CCMIS();

    //时间处理
    QTimer *timer = new QTimer(this);
    connect(timer,SIGNAL(timeout()),this,SLOT(time_dispose()));//信号槽机制
    timer->start(60000);

    //限制输入    
    QRegExp regx("[0-9]+$");//正则表达式，只允许输入0~9
    QValidator *validator = new QRegExpValidator(regx, ui->UserNameLineEdit);
    ui->UserNameLineEdit->setValidator(validator);//界面输入控制
}
```
### 2. json相关代码示例
```c++
//由链表生成 json
jsonxx::Array CCMIS::LinkListToJson(Information* info_list)
{
    jsonxx::Array array;

    Information* i = info_list->next;
    while (i != NULL) {
        jsonxx::Object obj;

        obj << JSON_KEY_TAG << i->tag;
        obj << JSON_KEY_YEAR << i->year;
        obj << JSON_KEY_MONTH << i->month;
        obj << JSON_KEY_DAY << i->day;
        obj << JSON_KEY_HOUR << i->hour;
        obj << JSON_KEY_MINUTE << i->minute;
        obj << JSON_KEY_SECOND << i->second;
        obj << JSON_KEY_ONUMBER << i->Onumber;
        obj << JSON_KEY_INUMBER << i->Inumber;
        obj << JSON_KEY_MONEY << i->money;
        array << obj;
        i=i->next;
    }
    return array;
}

//由本地读取的 json 建立链表
bool CCMIS::ReadInf(string filename)
{
    string fileALLReadIn = ReadAllFileToQString(filename);

    if (!fileALLReadIn.empty()) {
        jsonxx::Array array;
        array.parse(fileALLReadIn);             //解析 json
        for (unsigned long i = 0; i < array.size(); i++)  //迭代构造
        {
            Information* info = new Information();

            info->tag = array.get<jsonxx::Object>(i).
                    get<jsonxx::String>(JSON_KEY_TAG);
            info->year = array.get<jsonxx::Object>(i).
                    get<jsonxx::Number>(JSON_KEY_YEAR);
            info->month = array.get<jsonxx::Object>(i).
                    get<jsonxx::Number>(JSON_KEY_MONTH);
            info->day = array.get<jsonxx::Object>(i).
                    get<jsonxx::Number>(JSON_KEY_DAY);
            info->hour = array.get<jsonxx::Object>(i).
                    get<jsonxx::Number>(JSON_KEY_HOUR);
            info->minute = array.get<jsonxx::Object>(i).
                    get<jsonxx::Number>(JSON_KEY_MINUTE);
            info->second = array.get<jsonxx::Object>(i).
                    get<jsonxx::Number>(JSON_KEY_SECOND);
            info->Inumber= array.get<jsonxx::Object>(i).
                    get<jsonxx::Number>(JSON_KEY_INUMBER);
            info->Onumber= array.get<jsonxx::Object>(i).
                    get<jsonxx::Number>(JSON_KEY_ONUMBER);
            info->money= array.get<jsonxx::Object>(i).
                    get<jsonxx::Number>(JSON_KEY_MONEY);

            InsertInf(info);
        }
    }
    return true;
}
```
### 3. 表格功能基本代码示例
```c++

```
### 4. 链表插入算法示例
```c++
void CCMIS::InsertInf(Information* tempinf)
{
    Information* in = mInfo;

    while (in->next != NULL &&
           Information::InfoToDateTime(in->next) < 
           Information::InfoToDateTime(tempinf)) {
        in = in->next;
    }

    tempinf->next = in->next;
    in->next = tempinf;

    totalInfoCount++;
}
```
### 5. 链表删除算法示例
```c++
void CCMIS::DeleteInf(Information *tempinf)
{
    if (tempinf == NULL)
        return;

    Information* i = mInfo;
    while (i != NULL) {
        if (i->next == tempinf)
            break;
        i = i->next;
    }

    if (i != NULL)
    {
        qDebug()<<QString::fromLocal8Bit(i->tag.data());
        i->next = tempinf->next;
        delete tempinf;

        totalInfoCount--;
    }
}
```
### 6. 新建交易信息
```c++
int CCMIS::NewTransaction(int onum, int inum, int mon)
{
    if (mon <= 0)
        return MESSAGE_TRANSACTION_MONEY_LOWER_THAN_ZERO;

    User* u = GetUserByNum(onum);
    if (u == NULL)
        return MESSAGE_TRANSACTION_NO_USER;     //学生、教职工号不存在，交易失败

    Shop* s = GetShopByNum(inum);
    if (s == NULL)
        return MESSAGE_TRANSACTION_NO_SHOP;     //商号不存在，交易失败

    time_t tt = time(NULL);
    tm* t= localtime(&tt);


    if (inum / 1000 == GROUP_CANTEEN)           //收款方是食堂组
    {
        if (mon > 5000 || GetTotalCanteenConsumptionByDay
                (t->tm_year + 1900, t->tm_mon + 1, t->tm_mday, onum) + mon > 10000)
        {
            return MESSAGE_TRANSACTION_OVERFLOW;    //超过每笔消费或单日限制
        } else {    //交易条件具备，开始交易

            if (u->balance < mon)  //余额不足
                return MESSAGE_TRANSACTION_BALANCE_NOT_ENOUGH;

            u->balance -= mon;
            Information* info = BuildInfo(onum, inum, mon);
            InsertInf(info);

            if (u->number >= USER_TEA_EMP_BEGIN &&
                    u->number <= USER_TEA_EMP_END &&
                    mon > 2000)   //教职工单次消费超20
            {
                NewSubsidy(u);
            } else {
                JsonThread* jthread = new JsonThread(this, THREAD_TYPE_W_USER);
                jthread->start();
                jthread = new JsonThread(this, THREAD_TYPE_W_INFO);
                jthread->start();
            }
            return MESSAGE_TRANSACTION_SUCCESS;
        }
    } else if (inum / 1000 == GROUP_MARKET) {   //收款方是超市组
        if (GetTotalCanteenAndMarketConsumptionByDay
                (t->tm_year + 1900, t->tm_mon + 1, t->tm_mday, onum) + mon > 10000)
        {
            return MESSAGE_TRANSACTION_OVERFLOW;    //超过单日限制
        } else {
            if (u->balance < mon)  //余额不足
                return MESSAGE_TRANSACTION_BALANCE_NOT_ENOUGH;

            u->balance -= mon;
            Information* info = BuildInfo(onum, inum, mon);
            InsertInf(info);

            JsonThread* jthread = new JsonThread(this, THREAD_TYPE_W_USER);
            jthread->start();
            jthread = new JsonThread(this, THREAD_TYPE_W_INFO);
            jthread->start();

            return MESSAGE_TRANSACTION_SUCCESS;
        }
    } else if (inum / 1000 == GROUP_BATH) {
        if (u->balance + u->coupon < mon)   //余额不足
            return MESSAGE_TRANSACTION_BALANCE_NOT_ENOUGH;

        if (mon < 200)
            mon = 200;    //至少消费2元

        if (u->coupon > 0)   //洗漱券有余额
        {
            if (u->coupon >= mon)   //洗漱券余额超过 mon
            {
                u->coupon -= mon;

                Information* info = BuildInfo(onum, inum + 50, mon);    //转券账户
                InsertInf(info);
            } else {    //否则先扣coupon，再扣balance
                u->balance -= (mon - u->coupon);

                if (u->coupon != 0)
                {
                    //转券账户
                    Information* info = BuildInfo(onum, inum + 50, u->coupon);
                    InsertInf(info);
                }

                //转普通账户
                Information* info = BuildInfo(onum, inum, mon - u->coupon);
                InsertInf(info);

                u->coupon = 0;
            }
        } else {
            u->balance -= mon;
        }

        JsonThread* jthread = new JsonThread(this, THREAD_TYPE_W_USER);
        jthread->start();
        jthread = new JsonThread(this, THREAD_TYPE_W_INFO);
        jthread->start();

        return MESSAGE_TRANSACTION_SUCCESS;
    }

    return MESSAGE_TRANSACTION_UNKNOWN; //未知错误
}
```
### 7. 数据处理代码示例
```c++

```
## 6. 交互逻辑

  ![CCMIS_Organization](https://github.com/Kingrealer/CCIMS/wiki/images/CCIMS_Organization.jpeg)

## 7. 实验结果展示
### 1. 登陆窗口
* 主窗口

  ![MainWindow](https://github.com/Kingrealer/CCIMS/wiki/images/MainWindow.png)

### 2. 管理员窗口
* 主窗口

  ![AdministratorMainWindow](https://github.com/Kingrealer/CCIMS/wiki/images/AdministratorMainWindow.png)

* 查询窗口

  ![AdministratorSCWindow](https://github.com/Kingrealer/CCIMS/wiki/images/AdministratorSCWindow.png)

* 工作窗口

  ![AdministratorLeadWindow](https://github.com/Kingrealer/CCIMS/wiki/images/AdministratorLeadWindow.png)
### 3. 场所（总商店）窗口
* 主窗口

  ![PlaceMainWindow](https://github.com/Kingrealer/CCIMS/wiki/images/PlaceMainWindow.png)
### 4. 商店窗口
* 主窗口

  ![ShopMainWindow](https://github.com/Kingrealer/CCIMS/wiki/images/ShopMainWindow.png)

* 查询窗口

  ![ShopSearchWindow](https://github.com/Kingrealer/CCIMS/wiki/images/ShopSearchWindow.png)

* 工作窗口

  ![ShopServiceWindow](https://github.com/Kingrealer/CCIMS/wiki/images/ShopServiceWindow.png)
### 5. 用户窗口
* 主窗口

  ![UserMainWindow](https://github.com/Kingrealer/CCIMS/wiki/images/UserMainWindow.png)

* 查询窗口

  ![UserSearchWindow](https://github.com/Kingrealer/CCIMS/wiki/images/UserSearchWindow.png)

* 工作窗口

  ![UserRechargeWindow](https://github.com/Kingrealer/CCIMS/wiki/images/UserRechargeWindow.png)
### 6. 其他

- 信息改动弹窗

  ![AdministratorAddDialog](https://github.com/Kingrealer/CCIMS/wiki/images/AdministratorAddDialog.png)

- 进度条

  ![ProgressDialog](https://github.com/Kingrealer/CCIMS/wiki/images/ProgressDialog.png)
## 8. 总结