pipeline {
    // Указываем, что сборка идет на вашем конкретном агенте (Mac_Slave)
    agent { label 'target_node' } 

    stages {
        // ЭТАП 1: Статический анализ кода
        stage('Static Analysis') {
            steps {
                echo 'Запуск Checkstyle...'
                // Выполняем требование по статическому анализу
                // Флаг -Dcobertura.skip=true нужен, чтобы избежать ошибок Java 25
                sh 'cd Java && mvn checkstyle:check -Dcobertura.skip=true'
            }
        }

        // ЭТАП 2: Сборка и тестирование
        stage('Build & Test') {
            steps {
                echo 'Компиляция и запуск тестов...'
                // verify запускает тесты и JaCoCo
                sh 'cd Java && mvn clean verify -Dmaven.test.failure.ignore=true -Dcobertura.skip=true'
            }
            post {
                always {
                    // Публикация отчета JaCoCo в интерфейс Jenkins
                    jacoco execPattern: '**/target/jacoco.exec'
                }
            }
        }

        // ЭТАП 3: Хранение в двоичном репозитории
        stage('Archive') {
            // Условие: сохраняем артефакт только для главной ветки (master)
            when { branch 'master' } 
            steps {
                echo 'Архивация собранного JAR-файла...'
                // Выполняем требование по хранению кода
                archiveArtifacts artifacts: 'Java/target/*.jar', fingerprint: true
            }
        }
    }
}