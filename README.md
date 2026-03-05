# oddball-code-challenge-repo-1772733096130-humphrey-full-stack-developer

# Coding Challenge

## Problem Description
Gabriel, for the Full Stack Developer position, you will be tasked with building a simple data visualization application. This challenge is designed to test your skills in both frontend and backend development at an intermediate level. 

## Requirements
- Create a simple web application that fetches healthcare data from a given API and displays it in a table.
- Implement a search feature that allows users to filter the displayed data by a specified field.
- Ensure that the application is responsive and accessible.
- Include error handling for API calls.
- Use modern JavaScript frameworks for the frontend and a Node.js/Express backend.

## Technical Specifications  
- Frontend: React
- Backend: Node.js with Express
- Database: In-memory JSON data for simplicity
- The application should be deployable on a local server.
- You have 90 minutes to complete this challenge.

## Starter Files

### File 1: `server.js`
```javascript
const express = require('express');
const cors = require('cors');

const app = express();
const PORT = process.env.PORT || 5000;

app.use(cors());
app.use(express.json());

let healthcareData = [
    { id: 1, name: "Patient A", age: 30, condition: "Diabetes" },
    { id: 2, name: "Patient B", age: 45, condition: "Hypertension" },
    { id: 3, name: "Patient C", age: 55, condition: "Asthma" },
];

app.get('/api/data', (req, res) => {
    res.json(healthcareData);
});

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

### File 2: `App.js`
```javascript
import React, { useEffect, useState } from 'react';

function App() {
    const [data, setData] = useState([]);
    const [searchTerm, setSearchTerm] = useState('');

    useEffect(() => {
        fetch('http://localhost:5000/api/data')
            .then(response => response.json())
            .then(data => setData(data));
    }, []);

    const filteredData = data.filter(item =>
        item.name.toLowerCase().includes(searchTerm.toLowerCase())
    );

    return (
        <div>
            <h1>Healthcare Data</h1>
            <input 
                type="text" 
                placeholder="Search by name" 
                onChange={e => setSearchTerm(e.target.value)} 
            />
            <table>
                <thead>
                    <tr>
                        <th>Name</th>
                        <th>Age</th>
                        <th>Condition</th>
                    </tr>
                </thead>
                <tbody>
                    {filteredData.map(item => (
                        <tr key={item.id}>
                            <td>{item.name}</td>
                            <td>{item.age}</td>
                            <td>{item.condition}</td>
                        </tr>
                    ))}
                </tbody>
            </table>
        </div>
    );
}

export default App;
```

### File 3: `index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Healthcare Data Visualization</title>
</head>
<body>
    <div id="root"></div>
    <script src="index.js"></script>
</body>
</html>
```

## Sample Data (if applicable)
No additional sample data is required as the data is hard-coded within the server file.

## Evaluation Criteria
- Correctness: The application should function as specified.
- Code Quality: Code should be clean and maintainable.
- Responsiveness and Accessibility: The UI should be user-friendly and accessible.
- Error Handling: Proper API error handling should be implemented.

## Submission Instructions
Please submit your completed files in a zip format. Include all necessary files to run the application, ensuring that the structure is maintained.