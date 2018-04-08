# 程序设计基础课程设计——CCIMS报告

指导老师：**吕帅**

| 作者 | 学号 | 教学号 | 贡献比 |
|:-:|:-:|:-:|:-:|
| 刘  威 | 21160439 | 51160420 | ？% |
| 王泽霖 | 21160237 | 32160722 | ？% |
| 陆子旭 | 21160439 | 51160420 | ？% |

## 1. 实验题目与要求
### 1. 编写一个C语言程序，实现校园卡管理信息系统，至少能够管理30张卡片的100条的刷卡信息。
* 其中:
1. 校园卡刷卡信息包括4类:存款，食堂消费，超市消费，洗漱消费。 
2. 存款:存款时间、存款金额。 
3. 食堂消费信息包括:商家序号(明确对应具体食堂和具体商家)、消费时间、消费金额(单次不超过50元，一天不超过100元)。特殊情况:教职工在食堂每次消费超过20元，立即返还5元补贴至校园卡中。
4. 超市消费信息包括:商家序号(明确对应具体超市和具体商家)、消费时间、消费金额(与食堂消费总和一天不超过 100 元)。
5. 洗漱消费信息包括:洗漱间编号(明确对应具体浴池和具体洗漱间)、消费时间、消费金额(以一次洗漱的用水量自行设计开销计算方式，最低消费2元，最高额度不限，不计入食堂、超市消费的额度限制)。特殊情况:学生的洗漱消费，学校每月初为学生提供1张额度为100元的洗漱券，仅限当月使用，过期作废，学生的洗漱消费将优先从洗漱券中扣除，直到扣完为止，后续消费将变为校园卡的正常消费。
* 约定:
1. 为了方便，假定系统管理不超过10个食堂、不超过5个超市、不超过5个浴池，每个食堂不超过10个商家，每个浴池不超过20个洗漱间。请为商家序号、洗漱间编号等设计一个统一的序号，保证长度较短且含义清晰。
2. 存款、消费时间主要包括具体日期、小时、分钟、秒。
3. 各种金额信息自行设计统一的结构体能够精确表示元、角、分，且约定 校园卡的现有金额不超过 1000.00 元，洗漱消费之外的单次开销不超过 100.00 元。
4. 校园卡号定义为一个4位标识符，应从卡号能够区分教工、职工和学生。
5. 校园卡的卡号、校园卡当前余额信息、洗漱券当前余额信息，整体存放在一个文件中。
* 具体功能要求如下:
1. 【增加】能够从文件中录入多次刷卡信息，也能够随时录入1次刷卡信息。 注意:需要考虑各种类型的不规范、不合理或错误数据，如:序号位数不对，时间格式不对等。【重点考察】
2. 【修改】能够随时修改1次刷卡信息。按照财务规范，如需修改错误的刷卡信息，应将当前错误消费予以退账后，再补充添加正确的消费记录。【重点考察】
3. 【删除】能够随时删除1次刷卡信息。 
4. 【查询】能够按照顺序打印某人的刷卡信息(按照校园卡号检索)。 
5. 【统计】能够统计每个食堂、超市、浴池的累计营业额形成文件报表。【重点考察】 
6. 【补贴信息】能够统计所有补贴情况。
7. 【某段时间范围内的刷卡信息】能够打印某段时间范围内的所有刷卡信息。 【重点考察】
8. 【存储】能够将当前系统中的所有信息保存到文件中。 
9. 其它你认为有用的附加功能，可酌情添加。
### 2. 课程设计要求 按照指导教师的要求进行分组和任务分工，完成指定任务。具体实验要求如下:
1. 保证出勤和纪律，服从指导教师的安排。
2. 每组不超过 4 人，每组提交 1 份实验报告，明确标明成员的任务分工和完成情况。
3. 所提交的C语言源程序需要含有必要的代码注释。 
4. 指导教师按照平时考核、代码和实验报告质量、任务分工和完成比例、界面美观和人性化、个人和团队答辩情况等环节综合评定最终成绩。
* 重要说明 1:全程链表实现。
* 重要说明 2:请按照人性化的方式设计具体功能，如:增加的刷卡信息仅含有部分数据，灵活的数据输入方式，软件使用人员操作失误，用户希望的多样化的查询和统计方式，清晰美观的输出方式。
### 3. 成绩说明 五分制:
* 优秀15%左右；良好35%左右；及格和不及格15%左右。
* 旷课比例达到20%(1次)，最高成绩为中等；旷课比例达到40%(2次)，取消答辩资格，成绩为不及格。
## 2. 实验地点与环境
* 实验地点：吉林大学
* 实验环境：Qt5.10.1
## 3. 算法设计与分析
* 整题考虑使用Qt做界面，C语言写后端。所以整个系统分为两部分：前端界面和后端系统

* 首先考虑后端：基于题目要求，我们在内存中创建三个链表保存数据，其一用户，其二商户，其三消费记录，分别对应外存中三个json数据文件。

* 后端中内存中维护三个链表：

  * 其一用户结点，保存用户名，用户编号，用户密码，卡内余额，洗漱券余额（如果是学生）；
  * 其二商户结点：保存商户名，商户号，商户密码，此外，对每个大商铺均设置有用于统计整个大商铺的用户。对于洗漱间商户，考虑到可能出账源不同（洗漱券或者卡内余额），特别设置了单独的用券洗漱账户，该账户无法登陆，编号为洗漱间编号 + 50 ，与洗漱间一一对应，有效地解决了用券洗漱的问题 。//todo
  * 其三消费信息结点：保存消费日期、时间，入账用户号，出帐用户号，消费金额，消费流水号（该流水号由上述数据唯一生成，作为查找消费信息的凭据）
  * 在数据处理上，严格判断了相关数据的条件，基于链表，进行了整体的数据排序与筛选。其中三个表的存储模式，在数据冗余和处理时间上达成了较好的平衡，提高了程序的可靠性。对关键事件的处理上，用嵌套的判断语句严格判断与执行，保证了程序的可靠性。

* 后端中外存使用 json 保存数据：其优点是，简洁和清晰的层次结构，首先易于人阅读和编写，同时 json 也是文本文件，易于机器解析和生成。

* 此外，同时我们使用多线程方式读写文件，读写文件线程与显示操作线程独立，有效地缓减前端界面的运行压力。

* 其次考虑前端界面，我们选择用Qt库做图形界面，通过父子窗口实现界面的切换；并利用qt的信号槽机制，达成各类事件，如点击按钮、计算时间、刷新数据等功能的实现；同样的，对qt原有控件进行了延伸拓展，通过指针组合自带控件，使其更方便的为本题所用；进一步的，通过对输入窗口的限制输入，有效减少了非法输入的存在，简化了程序的编写与维护。

  * 在关键信息的输入上，用正则表达式方式禁止非法输入，同时多重条件判断也增强了输入可靠性。//todo 前端再说一些

  ​
## 4. 程序代码与注释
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
    //关联enter键
    QShortcut *en_key=new QShortcut(QKeySequence(Qt::Key_Enter),this);
    connect(en_key,SIGNAL(activated()),this,SLOT(on_pushButton_clicked()));
    QShortcut *re_key=new QShortcut(QKeySequence(Qt::Key_Return),this);
    connect(re_key,SIGNAL(activated()),this,SLOT(on_pushButton_clicked()));
    //创建系统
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
void Table_Parent::init_Subsidy_Header()
{

    mTable->setColumnCount(6);
    mTable->setHorizontalHeaderLabels(
           QStringList()<<"日期" <<"时间" <<"入帐号"<<"被补助人"<<"金额"<<"流水号");
    mTable->horizontalHeader()->setStretchLastSection(true); //就是这个地方
    int RowCount = 0;
    Information* iter = mCCMIS->GetInfoPointer() ->next;
    while(iter!=NULL){
        if(iter->Onumber == 2)
            show_One_Info_Same_Num(iter,RowCount,iter->Inumber);
        iter = iter->next;
    }
    RowCount = 0;
    return;
}
void Table_Parent::show_One_Info_All(Information *one_info, int row_index)
{
    //每个项目转成QString
    QString InName  = mCCMIS->GetAllNameByNum(one_info->Inumber);
    QString OutName = mCCMIS->GetAllNameByNum(one_info->Onumber);
    QString InNumStr = QString::number(one_info->Inumber).sprintf("%04d",one_info->Inumber);
    QString OutNumStr = QString::number(one_info->Onumber).sprintf("%04d",one_info->Onumber);
    QDateTime info_date_time = Information::InfoToDateTime(one_info);
    QString Date = info_date_time.toString("yyyy-MM-dd");
    QString Time = info_date_time.toString("hh:mm:ss");
    QString Money = Information::InfoToMoneyStr(one_info);
    QString tag = QString::fromLocal8Bit(one_info->tag.data());
    //插入一行
    mTable->insertRow(row_index);

   // 参见顺序<<"日期" <<"时间" <<"出账号"<<"出账账户"<<"入账号"<<"入账账户"<<"金额"
    mTable->setItem(row_index,0,new QTableWidgetItem(Date));
    mTable->setItem(row_index,1,new QTableWidgetItem(Time));
    mTable->setItem(row_index,2,new QTableWidgetItem(OutNumStr));
    mTable->setItem(row_index,3,new QTableWidgetItem(OutName));
    mTable->setItem(row_index,4,new QTableWidgetItem(InNumStr));
    mTable->setItem(row_index,5,new QTableWidgetItem(InName));
    mTable->setItem(row_index,6,new QTableWidgetItem(Money));
    mTable->setItem(row_index,7,new QTableWidgetItem(tag));
}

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
### 6. 数据处理代码示例
```c++

```
## 5. 实验结果与分析
### 1. 登陆窗口
* 主窗口

  ![Alt text](/images/MainWindow.png "MainWindow")
### 2. 管理员窗口
* 主窗口
* 查询窗口
* 工作窗口
### 3. 场所（总商店）窗口
* 主窗口
### 4. 商店窗口
* 主窗口
* 查询窗口
* 工作窗口
### 5. 用户窗口
* 主窗口
* 查询窗口
* 工作窗口
### 6. 其他