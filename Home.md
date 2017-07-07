elasticsearch.yml:

############################

cluster.name: my-application

node.name: node-1

network.host: 0.0.0.0

http.port: 9200

http.cors.enabled: true 

http.cors.allow-origin: "*"

node.master: true

node.data: true


##########################


head:Gruntfile.js

##########################

       connect: {

	        server: {

				options: {

					hostname:'*',

					port: 9100,

					base: '.',

					keepalive: true

				}

			}

		}

##########################


Es启动在bin目录下的elasticSearch，head启动命令为grunt server