<!DOCTYPE html>
<html>
<head>
    <title>Проверка значения свойства</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 500px;
            margin: 50px auto;
            padding: 20px;
        }
        .container {
            background: #f5f5f5;
            padding: 30px;
            border-radius: 8px;
            text-align: center;
        }
        .input-group {
            display: flex;
            flex-direction: column;
            gap: 10px;
            margin-bottom: 20px;
        }
        input {
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 16px;
        }
        button {
            padding: 12px 24px;
            background: #007bff;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 16px;
        }
        .result {
            margin-top: 20px;
            padding: 20px;
            border-radius: 4px;
            font-weight: bold;
            font-size: 18px;
            color: #000000;
        }
        .true {
            color: #35c628;
        }
        .false {
            color: #b92119;
        }
        .result-value {
            font-weight: bold;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Проверка значения свойства</h1>
        <div class="input-group">
            <input type="text" id="objectInput" placeholder='Введите объект (например: имя: Иван, возраст: 30)'>
            <input type="text" id="keyInput" placeholder="Введите ключ">
            <input type="text" id="valueInput" placeholder="Введите значение">
            <button onclick="checkPropertyValue()">Проверить</button>
        </div>
        <div id="result" class="result"></div>
    </div>

    <script>
        function isValueEqual(obj, key, value) {
            return obj[key] === value;
        }

        // Функция для преобразования строки в объект
        function parseObjectFromString(str) {
            const obj = {};
            // Разделяем строку по запятым
            const pairs = str.split(',');
            
            for (let pair of pairs) {
                // Разделяем каждую пару по двоеточию
                const [key, value] = pair.split(':').map(item => item.trim());
                
                if (key && value !== undefined) {
                    // Преобразуем значение в правильный тип
                    if (value === 'true' || value === 'истина') {
                        obj[key] = true;
                    } else if (value === 'false' || value === 'ложь') {
                        obj[key] = false;
                    } else if (!isNaN(value) && value !== '') {
                        obj[key] = Number(value);
                    } else {
                        obj[key] = value;
                    }
                }
            }
            return obj;
        }

        function checkPropertyValue() {
            const objectInput = document.getElementById('objectInput');
            const keyInput = document.getElementById('keyInput');
            const valueInput = document.getElementById('valueInput');
            const resultDiv = document.getElementById('result');
            
            const key = keyInput.value;
            const value = valueInput.value;
            const objString = objectInput.value;
            
            if (!objString || !key || !value) {
                resultDiv.innerHTML = 'Введите объект, ключ и значение';
                resultDiv.className = 'result false';
                return;
            }
            
            try {
                // Парсим объект из строки в формате "ключ: значение"
                const obj = parseObjectFromString(objString);
                
                // Преобразуем значение для проверки в правильный тип
                let convertedValue = value;
                if (value.toLowerCase() === 'true' || value === 'истина') convertedValue = true;
                else if (value.toLowerCase() === 'false' || value === 'ложь') convertedValue = false;
                else if (!isNaN(value) && value !== '') convertedValue = Number(value);
                
                const result = isValueEqual(obj, key, convertedValue);
                resultDiv.innerHTML = `Результат: <span class="result-value ${result}">${result}</span>`;
            } catch (error) {
                resultDiv.innerHTML = 'Ошибка: неверный формат объекта';
                resultDiv.className = 'result false';
            }
        }
    </script>
</body>
</html>
