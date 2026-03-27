node {
    stage('Clone Repository') {
        checkout scm
    }

    stage('Install Dependencies') {
        sh '''
            python3 -m venv venv
            . venv/bin/activate
            pip install -r requirements.txt
        '''
    }

    stage('Run Tests') {
        sh '''
            . venv/bin/activate
            pytest test_app.py -v
        '''
    }

    stage('Build') {
        sh '''
            echo "Build successful!"
            echo "App version: 1.0.0"
        '''
    }
}
