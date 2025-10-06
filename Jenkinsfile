pipeline{
	agent any
	stages{
		stage("Cloning"){
			steps{
				echo "Cloning the repository"
			}
		}
	stage("Program Execution"){
		steps{
			bat 'java Sample.java'
			}
		}
	}
}

