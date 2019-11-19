설정 파일 
; Web 서비스에 필요한 정보를 설정하는 XML 기반의 파일이다. 서버 프로그램을 시작할 때 읽어서 서버의 각 요소들을 설정한다.
 
1. \<webserver> 노드
    * 설정 파일에 root 노드이며, 하나의 <properties> 노드와 여러 개의 <host> 노드를 가진다.
    * 속성들 : 없음
    * 부모 노드 : 없음
    * 자식 노드
        1. \<properties> (필수) : 서버에 대한 속성을 설정한다.
        1. \<host> (한 개 이상 필수) : 웹 서버에서 서비스될 각 가상 호스트에 해당하는 정보를 설정한다.   
    * 예제
   ```{.xml}
    <?xml version=”1.0” encoding=”utf-8”>
    <webserver>
        <properties>
            … 서버 속성에 대한 설정 …
        </properties>
        <host>
           … 호스트1에 대한 설정 …
        </host>
        <host>
         … 호스트2에 대한 설정 …
        </host>
        …
    </webserver>
    ```

1. \<properties> 노드
    * 서버에 대한 속성을 설정한다. 
    * 속성 : 없음
    * 부모 노드 : \<webserver>
    * 자식 노드
        1. \<pooled_threads_count> (필수) : 서버에서 동적으로 사용되며 미리 확보해 놓는 스레드의 갯수를 설정한다. 
        1. \<server_header> (필수) : HTTP 응답에 Server헤더를 포함할지 여부를 설정한다.
        1. \<keep_alive> (필수) : 영속적인(Persistent) 연결 기능에 사용될 Keep-Alive timout 값과 max 값을 설정한다.
    * 예제
    ```{.xml}
    <properties>
        <pooled_thread_count ssl_handshaking="10" request_receiving="10" body_receiving="1" request_performing="10" reply_sending="10" file_reading="10" buffer_sending="10" proxy_connecting="1" ajp_proxing="1" http_proxing="1"/>
        <server_header send="true"/>
        <keep_alive timeout="3" max="10000"/>
        <processor_count ssl_handshaker="1" request_receiver="10" body_receiver="1" request_performer="1" reply_sender="1" buffer_sender="1" proxy_connector="1" ajp_proxier="1" http_proxier="1"/>
    </properties>
    ```

1. \<pooled_thead_count> 노드
    * 서버에서 동적으로 사용되기 위해 미리 확보된 스레드의 개수를 설정한다.
    * 속성
        1. ssl_handshaking : SSLHandshaker 프로세서, SSL Handshake 작업을 위해 확보되 스레드 개수
        1. request_receiving : RequestReceiver 프로세서, 요청을 받는 작업을 위해 확보된 스레드 개수
        1. body_receiving : BodyReceiver 프로세서, 요청 본문을 받는 작업을 위해 확보된 스레드 개수
        1. request_performing : RequestPerformer 프로세서, 요청을 수행하는 작업을 위해 확보된 스레드 개수
        1. reply_sending :  ReplySender 프로세서, 응답을 보내는 작업을 위해 확보된 스레드 개수
        1. file_reading : 파일 리소스를 읽는 작업을 위해 확보된 스레드 개수
        1. buffer_sending : BufferSender 프로세서, 응답 버퍼를 보내는 작업을 위해 확보된 스레드 개수
        1. proxy_connecting : ProxyConnector 프로세서, Tomcat이나 다른 HTTP 서버에 접속하는 작업을 위해 확보된 스레드 개수
        1. ajp_proxing : AjpProxier 프로세서, Ajp 서버(Tomcat)과의 통신을 처리하는 작업을 위해 확보된 스레드 개수
        1. http_proxing : HttpProxier 프로세서, 다른 HTTP 서버와의 통신을 처리하는 작업을 위해 확보된 스레드  개수
    * 부모 노드 : \<properties>
    * 자식 노드 : 없음
    * 예제 : \<properties> 참고
    
1. \<server_header> 노드
    * HTTP 응답에 Server헤더를 포함할지 여부를 설정한다.
    * 속성 
        1. send : HTTP 응답에 Server헤더를 포함할지 여부를 나타낸다. “true” 또는 “false”로 설정한다.
    * 부모 노드 : \<p1roperties>
    * 자식 노드 : 없음
    * 예제 : \<properties> 참고

1. \<keep_alive> 노드
    * 영속적인(Persistent) 연결 기능에 사용될 Keep-Alive timout 값과 max 값을 설정한다.
    * 속성
        1. timeout : 영속적인(Persistent) 연결 기능에 사용될 Keep-Alive timout을 설정한다.
        1. max : 영속적인(Persistent) 연결 기능에 사용될 Keep-Alive timout을 설정한다.
    * 부모 노드 : \<properties>
    * 자식 노드 : 없음
    * 예제 : \<properties> 참고

1. \<host> 노드
    * 웹 서버에서 서비스될 각 가상 호스트에 해당하는 정보를 설정한다.
    * 속성
        1. name : 이름을 설정한다.
        1. domain :  도메인 주소를 설정한다.
        1. ip :  배정된 IP 주소를 설정한다.
        1. port :  배정된 port 번호를 설정한다.
        1. default_charset : “text” 타입의 리소스들의 기본 Charset을 설정한다.
        1. default_allowed_method : 기본적으로 허락된 HTTP 요청 메소드 들을 설정한다. 값은 메소드 리스트를 콤마(,)로 분리해 나열할 수 있다. (예제 : “GET, HEAD, POST”) 
    * 부모 노드 : <webserver>
    * 자식 노드
        1. \<root_path> (필수) : 호스트에 루트 경로를 설정한다.
        1. \<resource_setting> : 웹 서버에서 서비스되는 각각의 리소스들에 대한 기능을 설정한다.
        1. \<custom_media_type> : 사용자 정의 미디어 타입을 추가한다.
        1. \<ssl_config> :  SSL 관련 속성들을 설정한다.
        1. \<proxy_infos> : AJP 또는 HTTP 프록시 정보를 설정한다.
    * 예제
    ```{.xml}
    <host name="host1" domain="" ip="192.168.1.1" port="8090" default_charset="utf-8" default_allowed_method="GET, HEAD">
         <root_path><![CDATA[/Users/neolord/WebServerHome/Host3]]></root_path>
    </host>
    ```
        
1. \<root_path> 노드
    * 호스트에 루트 경로를 설정한다. <not_serviced_files> 노드가 설정되어 있지 않으면, 루트 안에 포함된 모든 하위 디렉토리와 파일이 서비스 된다.  
    * 속성 : 없음
    * 부모 노드 : \<host>
    * 자식 노드
        1. CDATA (필수) : 루트 경로
    * 예제 : \<host> 참고
    
1. \<resource_setting> 노드
    * 웹 서버에서 서비스되는 각각의 리소스들에 대한 기능을 설정한다.
    * <resource_setting> 설명 참고
   
1. \<custom_media_type> 노드
    * 사용자 정의 미디어 타입을 추가한다
    * 속성 : 없음
    * 부모 노드 : \<host>
    * 자식 노드
        1. \<media_type> : 추가할 미디어 타입을 설정한다.
    * 예제
    ```{.xml}
    <host>
        <custom_media_types>
            <media_type ext="crf" type="report/clipreport4"/>
            <media_type ext="reb" type="report/clipreport3"/>
            <media_type ext="rex" type="report/clipreport2"/>
        </custom_media_types>
    </host>     
    ```

1. \<media_type> 노드
    * 추가할 미디어 타입을 설정한다.
    * 속성
        1. ext : 리소스 파일의 확장자.
        1. type : 미디어 타입
    * 부모 노드 : \<custom_media_type> 
    * 자식 노드 : 없음
    * 예제 : <custom_media_type> 참고

1.  \<ssl_config> 노드
    * SSL 관련 속성들을 설정한다.
    * <ssl_config> 설명 참고

1. \<proxy_infos> 노드
    * AJP 또는 HTTP 프록시 정보를 설정한다.
    * <proxy_infos> 설명 참고
