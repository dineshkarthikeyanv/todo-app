# Ex03 To-Do List using JavaScript
## Date:14/8/2026
REG NO: 212225230060
## AIM
To create a To-do Application with all features using JavaScript.

## ALGORITHM
### STEP 1
Build the HTML structure (index.html).

### STEP 2
Style the App (style.css).

### STEP 3
Plan the features the To-Do App should have.

### STEP 4
Create a To-do application using Javascript.

### STEP 5
Add functionalities.

### STEP 6
Test the App.

### STEP 7
Open the HTML file in a browser to check layout and functionality.

### STEP 8
Fix styling issues and refine content placement.

### STEP 9
Deploy the website.

### STEP 10
Upload to GitHub Pages for free hosting.
```
TODO.JSX

 import {useState,useRef} from "react";
import "../style/todo.css";
function ToDo()
{   
    const [tasks, setTask] = useState([]);
    const taskTextBox= useRef();
    const taskDescriptionBox= useRef();
    const taskKindBox= useRef();
    const taskDueDateBox= useRef();
    const taskDueTimeBox= useRef();
    const task={
        taskName:"",        
        taskDescription:"",
        taskKind:"",
        taskDueDate:"",
        taskDueTime:"" 
    }
    function addTask(){
        alert("Task Added");
    }
    return (<><header className="hero">
        DINESH KARTHIKEYAN V
        </header>
        
        <div className="main-container">
        <div className="row">
            <div className="item">
               <label>Add Task</label>
            </div>
            <div className="item">
                <input type="text" ref={taskTextBox} maxLength={10} placeholder="Please enter the task" disabled={false} title="Please enter the task"/>
            </div>
        </div>
        <br/>
        <div className="row">
            <div className="item">
               <label>Add Description</label>
            </div>
            <div className="item">
                <textarea ref={taskDescriptionBox} placeholder="Please enter the task description"></textarea>
            </div>
        </div>

        <div className="row">
            <div className="item">
               <label>Task Kind</label>
            </div>
            <div className="item">
                <select ref={taskKindBox}>
                    <option>Personal</option>
                      <option>College</option>
                        <option>Shopping</option>
                        <option>Workout</option>
                </select>
            </div>
        </div>

        <div className="row">
            <div className="item">
               <label>Due Date</label>
            </div>
            <div className="item">
                <input type="date" ref={taskDueDateBox}/>
            </div>
        </div>

        <div className="row">
            <div className="item">
               <label>Due Time</label>
            </div>
            <div className="item">
                <input type="time" ref={taskDueTimeBox}/>
            </div>
        </div>
        <div className="row">
            <div className="item">
               
            </div>
            <div className="item">
                 <button>Add</button>
                    </div>
        </div>
        </div>
        
        </>)
}

export default ToDo;
```
```
TODO.CSS

/* ==========================================
   GOOGLE FONT
========================================== */

@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap');

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

body{
    background:linear-gradient(135deg,#eef5ff,#dbeafe,#ede9fe);
    min-height:100vh;
    padding:40px 20px;
}

/* ==========================================
   HEADER
========================================== */

.hero{
    width:100%;
    text-align:center;
    font-size:2.5rem;
    font-weight:700;
    color:white;
    margin-bottom:35px;

    background:linear-gradient(90deg,#2563eb,#7c3aed);

    padding:22px;
    border-radius:18px;

    box-shadow:0 12px 30px rgba(37,99,235,.25);

    letter-spacing:1px;
}

/* ==========================================
   FORM CONTAINER
========================================== */

.main-container{

    width:min(850px,95%);
    margin:auto;

    background:rgba(255,255,255,.9);

    backdrop-filter:blur(15px);

    border-radius:20px;

    padding:35px;

    box-shadow:
        0 15px 35px rgba(0,0,0,.08);

    margin-bottom:40px;
}

/* ==========================================
   ROW
========================================== */

.row{

    display:flex;
    align-items:center;
    gap:20px;

    margin-bottom:18px;

    flex-wrap:wrap;
}

.item:first-child{
    flex:1;
    min-width:180px;
}

.item:last-child{
    flex:3;
}

label{

    font-weight:600;
    color:#334155;

    font-size:1rem;
}

/* ==========================================
   INPUTS
========================================== */

input,
textarea,
select{

    width:100%;

    padding:14px 16px;

    border:2px solid #dbeafe;

    border-radius:12px;

    outline:none;

    font-size:.95rem;

    transition:.3s;

    background:white;
}

textarea{
    resize:vertical;
    min-height:120px;
}

input:focus,
textarea:focus,
select:focus{

    border-color:#2563eb;

    box-shadow:
        0 0 0 4px rgba(37,99,235,.15);

    transform:scale(1.01);
}

/* ==========================================
   BUTTON
========================================== */

button{

    padding:14px 40px;

    border:none;

    border-radius:12px;

    background:linear-gradient(
        90deg,
        #2563eb,
        #7c3aed
    );

    color:white;

    font-size:1rem;

    font-weight:600;

    cursor:pointer;

    transition:.35s;
}

button:hover{

    transform:
        translateY(-3px)
        scale(1.04);

    box-shadow:
        0 10px 25px rgba(37,99,235,.3);
}

button:active{
    transform:scale(.96);
}

/* ==========================================
   TASK LIST
========================================== */

.task-list{

    width:min(1200px,95%);
    margin:auto;

    display:grid;

    grid-template-columns:
    repeat(auto-fit,minmax(320px,1fr));

    gap:25px;

    padding-bottom:50px;
}

/* ==========================================
   TASK CARD
========================================== */

.task-container{

    position:relative;

    background:white;

    border-radius:18px;

    padding:22px;

    overflow:hidden;

    transition:.35s;

    box-shadow:
        0 10px 25px rgba(0,0,0,.08);

    border:1px solid #e2e8f0;
}

.task-container::before{

    content:"";

    position:absolute;

    left:0;
    top:0;

    width:100%;
    height:5px;

    background:
    linear-gradient(
        90deg,
        #2563eb,
        #7c3aed,
        #06b6d4
    );
}

.task-container:hover{

    transform:
        translateY(-8px);

    box-shadow:
        0 20px 35px rgba(37,99,235,.18);
}

/* ==========================================
   TASK NAME
========================================== */

.task-name{

    font-size:1.25rem;

    font-weight:700;

    color:#1e293b;

    margin-bottom:15px;

    display:flex;

    align-items:center;

    gap:12px;
}

.task-name::before{

    content:"✓";

    width:34px;
    height:34px;

    display:flex;

    align-items:center;

    justify-content:center;

    border-radius:50%;

    background:#2563eb;

    color:white;

    font-weight:bold;
}

/* ==========================================
   DESCRIPTION
========================================== */

.task-description{

    color:#64748b;

    line-height:1.6;

    margin-bottom:18px;

    min-height:80px;
}

/* ==========================================
   KIND
========================================== */

.task-kind{

    display:inline-block;

    padding:8px 20px;

    border-radius:30px;

    background:
    linear-gradient(
        90deg,
        #2563eb,
        #7c3aed
    );

    color:white;

    font-size:.85rem;

    font-weight:600;

    margin-bottom:18px;
}

/* ==========================================
   DATE TIME
========================================== */

.task-due-date,
.task-due-time{

    display:flex;

    align-items:center;

    gap:10px;

    margin-top:10px;

    font-weight:600;

    color:#475569;
}

.task-due-date::before{
    content:"📅";
}

.task-due-time::before{
    content:"⏰";
}

/* ==========================================
   HOVER EFFECT
========================================== */

.task-container:hover .task-name{

    color:#2563eb;
}

.task-container:hover .task-kind{

    transform:scale(1.05);
}

/* ==========================================
   SCROLLBAR
========================================== */

::-webkit-scrollbar{

    width:10px;
}

::-webkit-scrollbar-thumb{

    background:#2563eb;

    border-radius:20px;
}

::-webkit-scrollbar-track{

    background:#edf2ff;
}

/* ==========================================
   RESPONSIVE
========================================== */

@media(max-width:768px){

.hero{

    font-size:2rem;
}

.main-container{

    padding:22px;
}

.row{

    flex-direction:column;

    align-items:stretch;
}

.item{

    width:100%;
}

button{

    width:100%;
}

.task-list{

    grid-template-columns:1fr;
}

.task-name{

    font-size:1.1rem;
}

}

/* ==========================================
   SMALL DEVICES
========================================== */

@media(max-width:480px){

.hero{

    font-size:1.6rem;

    padding:18px;
}

.main-container{

    padding:18px;
}

.task-container{

    padding:18px;
}

.task-kind{

    width:100%;

    text-align:center;
}

.task-description{

    min-height:auto;
}

}

.task-footer{
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin-top:20px;
    padding-top:15px;
    border-top:1px solid #e2e8f0;
    gap:10px;
    flex-wrap:wrap;
}
```
OUTPUT

<img width="1600" height="900" alt="WhatsApp Image 2026-08-16 at 10 43 22 AM" src="https://github.com/user-attachments/assets/421d4712-4ac7-475c-b2c9-4ae265c98d52" />

## RESULT
The program for creating To-do list using JavaScript is executed successfully.
```
