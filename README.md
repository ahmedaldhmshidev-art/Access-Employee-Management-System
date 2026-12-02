# Access Employee Management System

**A Simple Employee Management System Using Microsoft Access**

## Project Overview

This project is a simple Employee Management System developed using Microsoft Access.

It provides an interface for managing employee records, allowing users to add new employees, search for existing records using an employee ID, retrieve employee information, and delete records.

The project demonstrates the use of Microsoft Access tables, relationships, and forms to build a functional data management system without VBA programming.

## Features

- **Add Employee Records:** Enter and save new employee information.
- **Search Employees:** Search for an employee using their Employee ID.
- **Retrieve Employee Data:** Display matching employee information in the form fields.
- **Delete Records:** Remove employee records from the database.
- **Relational Database:** Organize employee and job data using a one-to-many relationship.

## Technologies Used

- Microsoft Access
- Relational Database Design
- Access Tables and Forms
- Built-in Access Form Controls

## Database Structure

The database consists of two main tables:

### 1. Jobs Table (الوظائف)

| Field Name | Data Type |
|---|---|
| Job ID | AutoNumber |
| Job Title | Short Text |

### 2. Employees Table (بيانات_الموظفين)

| Field Name | Data Type |
|---|---|
| Employee ID | AutoNumber |
| Employee Name | Short Text |
| Job | Short Text |
| Gender | Short Text |
| Marital Status | Short Text |
| Salary | Number |
| Registration Date | Date/Time |

## Database Relationships

The database uses a One-to-Many relationship between the Jobs and Employees tables.

- One job can be associated with multiple employees.
- Employee records are organized separately from job information.

## User Interface

The system provides a data entry form for managing employee records.

Available operations include:

- Adding a new employee.
- Searching by employee ID.
- Displaying retrieved employee information in the form fields.
- Deleting an employee record.

## Screenshots

### 1. Employee Data Entry Interface

![Employee Data Entry](Screenshots/01-Employee-Data-Entry.png)

### 2. Employee Table

![Employee Table](Screenshots/02-Employee-Table.png)

### 3. Jobs Table

![Jobs Table](Screenshots/03-Jobs-Table.png)

### 4. Database Relationships

![Database Relationships](Screenshots/04-Database-Relationships.png)

## Project File

The Microsoft Access database file is available in the `Database` directory.

**File:** `EmployeeManagement.accdb`

## How to Run

1. Download or clone this repository.
2. Open the `Database` folder.
3. Open `EmployeeManagement.accdb` using Microsoft Access.
4. Explore the employee data entry form.

## Project Purpose

This project was developed as a practical application of database management concepts using Microsoft Access, focusing on data organization, form-based data entry, record retrieval, and relational database design.

---

# نظام إدارة الموظفين باستخدام Microsoft Access

## نظرة عامة على المشروع

هذا المشروع عبارة عن نظام بسيط لإدارة بيانات الموظفين باستخدام Microsoft Access.

يوفر النظام واجهة لإدارة سجلات الموظفين، حيث يمكن للمستخدم إضافة بيانات الموظفين، والبحث عن موظف باستخدام رقمه، واسترجاع بياناته وعرضها داخل حقول النموذج نفسها، بالإضافة إلى حذف السجلات.

يهدف المشروع إلى تطبيق مفاهيم قواعد البيانات العلائقية وإدارة البيانات باستخدام الجداول والنماذج المدمجة في Microsoft Access دون استخدام برمجة VBA.

## مميزات النظام

- **إضافة الموظفين:** إدخال بيانات الموظفين وحفظها في قاعدة البيانات.
- **البحث عن الموظفين:** البحث باستخدام رقم الموظف.
- **استرجاع البيانات:** عرض بيانات الموظف الذي تم العثور عليه داخل حقول النموذج.
- **حذف السجلات:** إمكانية حذف سجلات الموظفين.
- **تنظيم البيانات:** استخدام جداول منفصلة للموظفين والوظائف مع علاقة واحد إلى متعدد.

## التقنيات المستخدمة

- Microsoft Access
- تصميم قواعد البيانات العلائقية.
- الجداول (Tables).
- النماذج (Forms).
- أدوات التحكم المدمجة في Access.

## هيكل قاعدة البيانات

تتكون قاعدة البيانات من جدولين رئيسيين:

### 1. جدول الوظائف (Jobs)

يستخدم لتخزين بيانات الوظائف.

| اسم الحقل | نوع البيانات |
|---|---|
| رقم الوظيفة | ترقيم تلقائي |
| الوظيفة | نص مختصر |

### 2. جدول بيانات الموظفين (Employees)

يستخدم لتخزين المعلومات الأساسية للموظفين.

| اسم الحقل | نوع البيانات |
|---|---|
| رقم الموظف | ترقيم تلقائي |
| اسم الموظف | نص مختصر |
| الوظيفة | نص مختصر |
| النوع | نص مختصر |
| الحالة الاجتماعية | نص مختصر |
| الراتب | رقم |
| تاريخ التسجيل | تاريخ/وقت |

## العلاقات بين الجداول

تستخدم قاعدة البيانات علاقة واحد إلى متعدد (One-to-Many) بين جدول الوظائف وجدول بيانات الموظفين.

- يمكن أن ترتبط الوظيفة الواحدة بعدة موظفين.
- يتم تنظيم بيانات الموظفين والوظائف في جدولين منفصلين.

## واجهة النظام

يوفر النظام نموذجاً لإدخال وإدارة بيانات الموظفين، ويتيح العمليات التالية:

- إضافة موظف جديد.
- البحث باستخدام رقم الموظف.
- استرجاع بيانات الموظف وعرضها في حقول النموذج.
- حذف سجل موظف.

## صور المشروع

### 1. واجهة إدخال بيانات الموظفين

![واجهة إدخال البيانات](Screenshots/01-Employee-Data-Entry.png)

### 2. جدول بيانات الموظفين

![جدول الموظفين](Screenshots/02-Employee-Table.png)

### 3. جدول الوظائف

![جدول الوظائف](Screenshots/03-Jobs-Table.png)

### 4. العلاقات بين الجداول

![العلاقات](Screenshots/04-Database-Relationships.png)

## ملف المشروع

تتوفر قاعدة بيانات Microsoft Access داخل مجلد `Database`.

**اسم الملف:** `EmployeeManagement.accdb`

## طريقة تشغيل المشروع

1. قم بتنزيل المستودع أو استنساخه.
2. افتح مجلد `Database`.
3. افتح ملف `EmployeeManagement.accdb` باستخدام Microsoft Access.
4. استكشف نموذج إدخال بيانات الموظفين.

## هدف المشروع

تم تطوير هذا المشروع كتطبيق عملي على مفاهيم إدارة قواعد البيانات باستخدام Microsoft Access، مع التركيز على تنظيم البيانات، وإدخال السجلات، واسترجاعها، وإدارة العلاقات بين الجداول.

---

**Author:** Ahmed Ali Aldhmshi

**Field:** Computer Science