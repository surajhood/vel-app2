pipeline {
			agent {
			label{
			
				label "slave-1"
				customWorkspace "/mnt/slave-1"
			}
			}
			stages {
			
				stage ("one"){
				
					steps {
						sh "sudo apt install apache2 -y"
					
					}
				
				}
				stage ("two"){
				
					steps {
						sh "sudo systemctl start apache2"
						sh "sudo systemctl enable apache2"
						sh "sudo cp -r index.html /var/www/html/"
						sh "sudo chmod -R 777 /var/www/html/"
					
					}
				}
			}			
}


