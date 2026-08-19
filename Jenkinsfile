stage('Install Dependencies') {
    steps {
        bat '"C:\\Users\\Lenovo\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m pip install --upgrade pip'
        bat '"C:\\Users\\Lenovo\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m pip install -r requirements.txt'
    }
}

stage('Run Tests') {
    steps {
        bat '"C:\\Users\\Lenovo\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m pytest'
    }
}