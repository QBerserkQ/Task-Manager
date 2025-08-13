# TaskManager
## Main Window
### The project was made in the QtCreator application in the C++ programming language.
(My native language is Russian, so all the buttons are in Russian, I will now name them from top to bottom - **Today**, **Week**, **Month**, **All tasks** and **Exit**.)
![fotoMainWindow](https://i.ibb.co/fV2X9PJH/2025-08-13-212410.png)
You can sort tasks by clicking on a specific button. They are automatically saved when you close the file. 

If you have completed a task and want to delete it, click on the check mark next to it, it will only be deleted when you close the file, clicking on the check mark again can cancel the execution.
___
## Create Window
(**Name**, **Description**, **Time**, **Date** | **Button = Create**)
![fotoCreateMenu](https://i.ibb.co/XxBR6Bhd/2025-08-13-213621.png)

The date and time are taken from your computer by default, but you can change it.
___
## Main code
```C++
#include "mainwindow.h"
#include "./ui_mainwindow.h"
#include <QDateTime>
#include <QTimer>
#include "createmenu.h"
#include <QJsonArray>
#include <QJsonObject>
#include <QJsonDocument>
#include <QFile>
#include <QCloseEvent>
#include <QPixmap>

MainWindow::MainWindow(QWidget *parent)
    : QMainWindow(parent)
    , ui(new Ui::MainWindow)
{
    ui->setupUi(this);

    setWindowTitle("TaskManager");

    loadTasksFromJson();

    QPixmap pix(":/res/img/mylogo21.png");
    int h = ui->labelIMG->height();
    int w = ui->labelIMG->width();

    ui->labelIMG->setPixmap(pix.scaled(w, h, Qt::KeepAspectRatio));

    QTimer *timer = new QTimer(this);
    connect(timer, &QTimer::timeout, this, [=]() {
        QDateTime now = QDateTime::currentDateTime();
        ui->labelDateTime->setText(now.toString("dd.MM.yyyy hh:mm"));
    });
    timer->start(1000);

    createMenu = new CreateMenu(this);

    connect(createMenu, &CreateMenu::textSaved, this, &MainWindow::addNewEntry);
    connect(ui->createbutton, &QPushButton::clicked, this, &MainWindow::on_createbutton_clicked);
    connect(ui->listWidget, &QListWidget::itemChanged, this, &MainWindow::on_listWidget_itemChanged);
    connect(ui->todaybutton, &QPushButton::clicked, this, &MainWindow::on_todaybutton_clicked);
    connect(ui->weekbutton, &QPushButton::clicked, this, &MainWindow::on_weekbutton_clicked);
    connect(ui->monthbutton, &QPushButton::clicked, this, &MainWindow::on_monthbutton_clicked);
    connect(ui->allbutton, &QPushButton::clicked, this, &MainWindow::on_allbutton_clicked);
    connect(ui->exitbutton, &QPushButton::clicked, qApp, &QApplication::quit);
}

MainWindow::~MainWindow()
{
    delete ui;
}

void MainWindow::on_createbutton_clicked()
{
    createMenu->show();
}

void MainWindow::saveCheckedIndex(){
    for(int i = 0; i < ui->listWidget->count(); i++){
        QListWidgetItem *item = ui->listWidget->item(i);
        QString key = item->text();

        if(item->checkState() == Qt::Checked){
            checkedIndexes.insert(key);
        }
        else{
            checkedIndexes.remove(key);
        }
    }
}

void MainWindow::restoreCheckedIndex(){
    for(int i = 0; i < ui->listWidget->count(); i++){
        QListWidgetItem *item = ui->listWidget->item(i);
        if(checkedIndexes.contains(item->text())){
            item->setCheckState(Qt::Checked);
        }
    }
}

void MainWindow::updateList(QListWidget *list, const QString &text){
    QListWidgetItem *item = new QListWidgetItem(text);
    item->setFlags(item->flags() | Qt::ItemIsUserCheckable);
    item->setCheckState(Qt::Unchecked);
    list->addItem(item);
}

void MainWindow::addNewEntry(const QString &name, const QString &description, const QString &time, const QString &date)
{
    Task task;
    task.name = name;
    task.description = description;
    task.time = time;
    task.date = date;

    tasks.insert(tasks.begin(), task);
    updateListDisplay();
}

void MainWindow::updateListDisplay()
{
    saveCheckedIndex();

    ui->listWidget->clear();

    for (const auto &t : tasks) {
        QString text = t.name + " | " + t.description + " | " + t.date + " - " + t.time;
        updateList(ui->listWidget, text);
    }

    restoreCheckedIndex();
}

void MainWindow::deleteTasks(){
    disconnect(ui->listWidget, &QListWidget::itemChanged,
               this, &MainWindow::on_listWidget_itemChanged);

    for (int row = ui->listWidget->count() - 1; row >= 0; --row) {
        QListWidgetItem *item = ui->listWidget->item(row);
        if (item->checkState() == Qt::Checked) {
            tasks.erase(tasks.begin() + row);
        }
    }

    connect(ui->listWidget, &QListWidget::itemChanged,
            this, &MainWindow::on_listWidget_itemChanged);
}

void MainWindow::on_listWidget_itemChanged(QListWidgetItem *item)
{   
    if (item->checkState() == Qt::Checked) {
        QFont font = item->font();
        font.setStrikeOut(true);
        item->setFont(font);
    } else {
        QFont font = item->font();
        font.setStrikeOut(false);
        item->setFont(font);
    }
}

void MainWindow::closeEvent(QCloseEvent *event) {
    deleteTasks();
    saveTasksToJson();
    event->accept();
}

void MainWindow::saveTasksToJson() {
    QJsonArray jsonArray;

    for (const Task &t : tasks) {
        QJsonObject obj;
        obj["name"] = t.name;
        obj["description"] = t.description;
        obj["date"] = t.date;
        obj["time"] = t.time;
        jsonArray.append(obj);
    }

    QJsonDocument doc(jsonArray);

    QFile file("tasks.json");
    if (file.open(QIODevice::WriteOnly)) {
        file.write(doc.toJson(QJsonDocument::Indented));
        file.close();
    }
}

void MainWindow::loadTasksFromJson() {
    QFile file("tasks.json");
    if (!file.open(QIODevice::ReadOnly))
        return;

    QByteArray data = file.readAll();
    file.close();

    QJsonDocument doc = QJsonDocument::fromJson(data);
    if (!doc.isArray())
        return;

    QJsonArray jsonArray = doc.array();
    tasks.clear();

    for (const QJsonValue &val : jsonArray) {
        if (!val.isObject()) continue;
        QJsonObject obj = val.toObject();

        Task t;
        t.name = obj["name"].toString();
        t.description = obj["description"].toString();
        t.date = obj["date"].toString();
        t.time = obj["time"].toString();

        tasks.emplace_back(t);
    }

    ui->listWidget->clear();

    for (const auto &t : tasks) {
        QString text = t.name + " | " + t.description + " | " + t.date + " - " + t.time;
        updateList(ui->listWidget, text);
    }
}

void MainWindow::on_todaybutton_clicked()
{
    saveCheckedIndex();

    ui->listWidget->clear();

    QDate today = QDate::currentDate();

    for (const auto &t : tasks) {
        QDate taskDate = QDate::fromString(t.date, "dd.MM.yyyy");

        if (taskDate.isValid() && taskDate == today) {
            QString text = t.name + " | " + t.description + " | " + t.date + " - " + t.time;
            updateList(ui->listWidget, text);
        }
    }

    restoreCheckedIndex();
}

void MainWindow::on_weekbutton_clicked()
{
    saveCheckedIndex();

    ui->listWidget->clear();

    QDate today = QDate::currentDate();

    int currentWeek, currentYear;
    int givenWeek, givenYear;

    currentWeek = today.weekNumber();
    currentYear = today.year();


    for (const auto &t : tasks) {
        QDate taskDate = QDate::fromString(t.date, "dd.MM.yyyy");

        givenWeek = taskDate.weekNumber();
        givenYear = taskDate.year();

        if ((givenWeek == currentWeek) && (givenYear == currentYear)) {
            QString text = t.name + " | " + t.description + " | " + t.date + " - " + t.time;
            updateList(ui->listWidget, text);
        }
    }

    restoreCheckedIndex();
}

void MainWindow::on_monthbutton_clicked()
{
    saveCheckedIndex();
    ui->listWidget->clear();

    QDate today = QDate::currentDate();

    int currentMonth, currentYear;
    int givenMonth, givenYear;

    currentMonth = today.month();
    currentYear = today.year();

    for (const auto &t : tasks) {
        QDate taskDate = QDate::fromString(t.date, "dd.MM.yyyy");

        givenMonth = taskDate.month();
        givenYear = taskDate.year();

        if ((givenMonth == currentMonth) && (givenYear == currentYear)) {
            QString text = t.name + " | " + t.description + " | " + t.date + " - " + t.time;
            updateList(ui->listWidget, text);
        }
    }

    restoreCheckedIndex();
}

void MainWindow::on_allbutton_clicked()
{
    saveCheckedIndex();

    ui->listWidget->clear();

    for (const auto &t : tasks) {
        QString text = t.name + " | " + t.description + " | " + t.date + " - " + t.time;
        updateList(ui->listWidget, text);
    }

    restoreCheckedIndex();
}
```
## The End.
