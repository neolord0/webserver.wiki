
1. \<resource_setting> 노드
    * 웹 서버에서 서비스되는 각각의 리소스들에 대한 기능을 설정한다.
    * 속성 : 없음
    * 부모 노드 : <host>
    * 자식 노드
        1. \<directory> : 하나의 디렉토리 리소스에 대한 기능을 설정한다.
        1. \<file> : 하나의 파일 리소스에 대한 기능을 설정한다.
        1. \<virtual_directory> : 가상 디렉토리를 추가하고 기능을 설정한다.
    * 예제
        ```{.xml}    
        <resource_setting>
            <directory url="/auth">
                <not_serviced_files>
                    <not_serviced_file name_pattern="*.aaa" inheritable="false" />
                </not_serviced_files>
                <filters>
                    <basic_authorization realm_description="This is the area of certification." username="neolord" password="1234" />
                </filters>
                <virtual_directory url="kkk/aaa">
                    <source_path><![CDATA[/Users/neolord/WebServerHome/virtual_test]]></source_path>
                </virtual_directory>
                <file url=”test.html>
                    <filters>
                        <basic_authorization realm_description="This is the area of certification." username="neolord" password="1234" />
                    </filters>             
                </file>
            </directory>
            <directory>
               ... directory 설정 ...
            </directory>
            <virtual_directory>
               ... virtual directory 설정 ...
            <virtual_directory>
            <file>
               ... file 설정 ...
            </file>
            </resource_setting>
        ```    

1. \<directory> 노드
    * 디렉토리 리소스에 대한 기능을 설정한다.
    * 속성
        1. url : 디렉토리 리소스를 선택할 수 있는 경로를 선택한다. <resource_setting> 노드의 자식 노드가 가지고 있는 url 속성값은 루트에서의 상대 경로로 해석되고,  <directory> 노드, <virtual_directory> 노드의 자식 노드가 가지고 있는 url 속성값은 <directory>노드, <virtual_directory> 노드로부터의 상대 경로로 해석된다.
            * 예) <resource_setting><directory url=”aaa/bbb”/></resource_setting> 이면 <directory> 노드는 루트에서의 상대 경로 “/aaa/bbb” 있는 디렉토리 리소스를 가리킨다..
            * 예) <resource_setting><directory url=”aaa/bbb”><directory url=”111/222”/></directory></resource_setting> 이면 바깥쪽의 <directory> 노드는 루트에서의 상대 경로 “/aaa/bbb” 있는 디렉토리 리소스를 가리키며 안쪽의 <directory> 노드는 루트에서의 상대 경로 “/aaa/bbb/111/222” 있는 디렉토리 리소스를 가리킨다.
    * 부모 노드 : <resource_setting>, <directory>, <virtual_directory>
    * 자식 노드
        1. \<default_file> : HTTP 요청 URL이 “/“로 끝날 때, 적용되는 파일 리소스의 이름을 설정한다. 
        1. \<not_serviced_files> : 디렉토리 안에 있으나 서비스 해선 안될 리소스의 이름을 설정한다.
        1. \<filters> : 디렉토리에 적용할 필터들을 추가한다.
        1. \<directory> : 디렉토리 안에 있는 하나의 디렉토리 리소스에 대한 기능을 설정한다.
        1. \<file> : 디렉토리 안에 있는 하나의 파일 리소스에 대한 기능을 설정한다.
        1. \<virtual_directory> : 디렉토리 안에 있는 가상 디렉토리를 추가하고 기능을 설정한다.
    * 예제 : <resource_setting> 참고.

1. \<virtual_directory> 노드
    * 가상 디렉토리를 만들고, 설정한다. 가상 디렉토리는 <root_path> 노드애서 설정된 루트 경로 밖에 특정 디렉토리를 서비스하고자 할 때 사용되는 기능이다.
    * 속성
    * url : 가상 디렉토리가 서비스될 경로를 설정한다. url 속성에 대한 설명은 <directory> 노드를 참고하길 바란다.
    * 부모 노드 : <resource_setting>, <directory>, <virtual_directory>
    * 자식 노드
        1. \<source_path> (필수) : 가상 디렉토리로 서비스할 리소스가 존재하는 경로를 설정한다. 아래와 같이 설정하면 물리적 경로 “/virtual1”에 포함된 리소스들이 “/kkk/aaa” 경로로 서비스된다. 
            ```{.xml}    
            <virtual_directory url="kkk/aaa">
                <source_path><![CDATA[/virtual1]]></source_path>
            </virtual_directory>
            ```    
        1. \<default_file> : HTTP 요청 URL이 “/“로 끝날 때, 적용되는 파일 리소스의 이름을 설정한다. 
        1. \<not_serviced_files> : 가상 디렉토리 안에 있으나 서비스 해선 안될 리소스의 이름을 설정한다.
        1. \<filters> : 가상 디렉토리에 적용할 필터들을 추가한다.
        1. \<directory> : 가상 디렉토리 안에 있는 하나의 디렉토리 리소스에 대한 기능을 설정한다.
        1. \<file> : 가상 디렉토리 안에 있는 하나의 파일 리소스에 대한 기능을 설정한다.
        1. \<virtual_directory> : 가상 디렉토리 안에 있는 가상 디렉토리를 추가하고 기능을 설정한다.
    * 예제 : <resource_setting> 참고.

1. \<file> 노드
    * 파일 리소스에 대한 기능을 설정한다.
    * 속성
        1.url : 파일 리소스를 선택할 수 있는 경로를 선택한다.
    * 부모 노드 : <resource_setting>, <directory>, <virtual_directory>
    * 자식 노드
        1. \<filters> : 파일에 적용할 필터들을 추가한다.
    * 예제
        ```{.xml}    
        <file url=”/aaa/bbb/ccc/index.html”>
            <filters>
                <basic_authorization realm_description="This is the area of certification." username="neolord" password="1234" />
            </filters>
        </file>
        ```    
      
1. \<default_file> 노드
    * HTTP 요청 URL이 “/“로 끝날 때, 적용되는 파일 이름을 설정한다.
    * 속성 : 없음
    * 부모 노드 : \<directory>, \<virtual_directory>
    * 자식 노드 
        1. 텍스트 (필수) : HTTP 요청 URL이 “/“로 끝날 때, 적용되는 파일 이름.
    * 예제
        ```{.xml}    
        <directory url="/">
            <default_file>index.html</default_file>
        </directory>
        ```    

1. \<not_serviced_files> 노드
    * 웹 서비스되지 말아야 하는 파일들을 설정한다.
    * 속성 : 없음
    * 부모 노드 : \<directory>, \<virtual_directory>
    * 자식 노드
        1. \<not_serviced_file> :  웹 서비스되지 않아야 하는 파일을 설정한다.
    * 예제
        ```{.xml}    
        <directory url="/">
            <not_serviced_files>
                <not_serviced_file name_pattern=”*.xxx” inheritable=”true” />
                <not_serviced_file name_pattern=”*.yyy” inheritable=”false” />
           </not_serviced_files>
        </directory>
        ```    

1. \<not_serviced_file> 노드
    * 웹 서비스되지 말아야 하는 파일 이름의 패턴을 설정한다.
    * 속성
        1. name_pattern : 서비스 되지 말아야 하는 파일 이름의 페턴을 설정한다.
        1. inheritable : 이 패턴을 하위 디렉토리에 적용할 것인지 여부를 설정한다.
    * 부모 노드 : \<not_serviced_files>
    * 자식 노드 : 없음
    * 예제 : \<not_serviced_files> 참고

1. \<source_path> 노드
    * 가상 디렉토리로 서비스할 리소스가 존재하는 경로를 설정한다.
    * 속성 : 없음
    * 부모 노드 : \<virtual_directory>
    * 자식 노드 
        1. CDATA (필수) : 가상 디렉토리로 서비스할 리소스가 존재하는 경로
    * 예제 : \<virtual_directory> 노드의 \<source_path> 노드에 대한 설명 참고

1. \<filters> 노드
    * 리소스에 적용될 필터들을 설정한다.
    * 속성  : 없음
    * 부모 노드 : \<directory>, \<virtual_directory>, \<file>
    * 자식 노드
        1. \<basic_authorization> : 리소스에 basic 타입의 인증 필터를 추가한다.
        1. \<expect_checking> : 리소스에 Expect를 체크하는 필터를 추가한다.
        1. \<allowed_method_checking> : 리소스에 허락된 메소드를 설정할 수 있는 필터를 추가한다.
        1. \<url_redirecting> : 리소스에 URL direct하는 필터를 추가한다 . 
        1. \<header_adding> : 리소스에 헤더를 추가하는 필터를 추가한다.
        1. \<charset_encoding> : 리소스에 charset을 변경하는 필터를 추가한다.
        1. \<content_encoding> : 리소스를 Content Encoding하는 필터를 추가한다.
    * 예제 : <resource_setting> 참고

1. \<basic_authorization> 노드
    * 리소스에 basic 타입의 인증 필터를 추가한다.
    * 속성
        1. realm_description : 인증 realm에 대한 설명을 설정한다.
        1. username : 인증 가능한 사용자 이름을 설정한다.
        1. password : 인증 가능한 암호를 설정한다.
    * 부모 노드 : \<filters>
    * 자식 노드 : 없음
    * 예제
        ```{.xml}    
        <directory url=”/security”>
            <filters>
                <basic_authorization realm_description=”security directory” username=”manager” password=”1234” />
            </filters>
        </directory>
        ```    

1. \<expect_checking> 노드
    * 리소스에 Expect를 체크하는 필터를 추가한다.
    * 속성 : 없음
    * 부모 노드 : \<filters>
    * 자식 노드
        1. \<fail_condition> : 실패 조건을 설정한다. 실패 조건이 true이면 클라이언트에 응답으로 “417 Expectation Failed”이 보내진다. <fail_condition>와 <fail_contition_list> 중 하나는 있어야 한다.
        1. \<fail_contition_list> : 실패 조건을 설정한다. 리스트 형태의 복잡한 조건으로 설정한다.
    * 예제
        ```{.xml}            
        <expect_checking>
            <fail_condition header="Content-Length" compare_op="GreaterThan" value="500" />
        </expect_checking>
        ... or ...
        <expect_checking>
            <fail_condition_list condition_op=”AND”>
                <condition header="Content-Length" compare_op="GreaterThan" value="500" />
                <condition_list condition_op=”OR”> 
                    <condition header="Content-Language" compare_op="Not Equal" value=”ko-kr" />
                    <condition header="Content-Type" compare_op="Include" value=”text" />
                </condition_list>
            <fail_condition_list>
        </expect_checking>
        ```    

1. \<fail_condition> 노드
    * expect_checking 필터의 실패 조건을 설정한다. 
    * 속성
        1. header : 조건에 사용될 헤더를 설정한다.
        1. compare_op : 비교 연산자를 설정한다. 이 값은 다음 중 하나를 선택한다.
            * “IsExist” : 해당 헤더에 조건 값이 존재하는지 비교한다.
            * “IsNotExist” : 해당 헤더에 조건 값이 존재하지 않는지 비교한다.
            * “IsInclude” : 해당 헤더에 조건 값이 포함되는지 비교한다.
            * “IsNotInclude” : 해당 헤더에 조건 값이 포함되지 않는지 비교한다.
            * “Equal” : 해당 헤더 값과 조건 값이 일치하는지 비교한다.
            * “NotEqual” : 해당 헤더 값과 조건 값이 일치하지 않는지 비교한다.
            * “LessThan” : 해당 헤더의 값이 조건 값보다 작은 값인지 비교한다.
            * “GreaterThan” : 해당 헤더의 값이 조건 값보다 큰 값인지 비교한다.
            * “LessEqual” : 해당 헤더의 값이 조건 값보다 작거나 같은지 비교한다.
            * “GreaterEqual” : 해당 헤더의 값이 조건 값보다 크거나 같은지 비교한다.
        1. value : 비교 값을 설정한다.
    * 부모 노드 : \<expect_checking>
    * 자식 노드 : 없음
    * 예제 : \<expect_checking> 참고

1. \<fail_condition_list> 노드
    * expect_checking 필터의 실패 조건을 설정한다. 리스트 형태의 복잡한 조건을 설정할 때 사용한다.
    * 속성
        1. condition_op : 자식 노드로 추가된 조건에 적용할 조건 연산자를 설정한다. 이 값은 “AND” 또는 “OR”로 설정한다.
    * 부모 노드 : \<except_checking>
    * 자식 노드
        1. \<condition> : 전체 조건을 구성하는 자식 조건.
        1. \<condition_list> : 전체 조건을 구성하는 자식 조건 중 복잡한 리스트 형태의 조건.
    * 예제 : \<expect_checking> 참고

1. \<condition> 노드
    * 조건을 설정한다. \<fail_condition> 참고
    * 속성 : \<fail_condition>와 동일.
    * 부모 노드 : \<fail_condition_list>, \<adding_condtion_list>, \<condition_list>
    * 자식 노드 : 없음
    * 예제 :  <expect_checking> 참고
    
1. \<condition_list> 노드
    * 조건을 설정한다. 리스트 형태의 복잡한 조건을 설정할 때 사용한다. \<fail_condition_list> 참고
    * 속성 : \<fail_condition_list>와 동일.
    * 부모 노드 : \<fail_condition_list>, \<adding_condtion_list>, \<condition_list>
    * 자식 노드 : \<fail_condition_list>와 동일
    * 예제 : <expect_checking> 참고

1. \<allowed_method_adding> 노드
    * 리소스에 허락된 요청 메소드를 추가한다.
    * 속성
        1. Methods : 추가된 요청 메소드를 설정한다. 값은 메소드 리스트를 콤마(,)로 분리해 나열할 수 있다. (예제 : “GET, HEAD, POST”) 리소스에 허락된 요청 메소드는 이 값과 <host>에 default_allowed_method 속성의 값에 의해 결정된다.
    * 부모 노드 :  \<filters>
    * 자식 노드 : 없음
    * 예제 
        ```{.xml}            
        <directory url="/post">
            <filters>
                <allowed_method_adding methods="POST" />
            </filters>
        </directory>
        ```

1. \<url_redirecting> 노드
    * 요청을 Redirecting하게 설정한다.
    * 속성
        1. rest_source_url_pattern : Redirecting할 요청 URI에 패턴을 설정한다. 이 값은 리소스의 경로부터 상대 경로 설정된다. 루트로부터의 경로가 “/abc/def” 인 디렉토리 리소스에 설정된 <url_redirecting> 필터가 rest_source_url_pattern 속성의 값으로 “/old/*.html”를 가진다면, Redirecting할 요청의 절대 경로의 패턴은 “/abc/def/old/*.html”이 된다.
        1. reply_code : 응답 코드를 설정한다. 301(Moved Permanently), 307(Temporary Redirect), 308(Permanent Redirect) 중 하나로 선택한다.
        1. target_url : Redirecting하게 될 URL을 설정한다. 이 값은 루트로부터의 경로로 설정한다.
    * 부모 노드 : \<filters>
    * 자식 노드 : 없음
    * 예제
        ```{.xml}            
        <directory url="/old">
            <filters>
                <url_redirecting rest_source_url_pattern="*.*" reply_code="301" target_url="/redirect.html" />
            </filters>
        </directory>
        ```            

1. \<header_adding> 노드
    * 응답에 추가된 헤더들을 설정한다.
    * 속성 : 없음
    * 부모 노드 : <filters>
    * 자식 노드
        1. \<adding_condition> : 헤더를 추가할 조건을 설정한다. 이 노드에 설정된 조건들은 응답의 헤더에 적용된다. 이 노드의 사용법은 <expect_checking>의 자식 노드인 <fail_condition>를 참고한다. 
        1. \<adding_condtion_list> : 헤더를 추가할 조건을 설정한다. 리스트 형태의 복잡한 조건으로 설정한다. 이 노드에 설정된 조건들은 응답의 헤더에 적용된다. 이 노드의 사용법은 <expect_checking>의 자식노드인 <fail_condition_list>를 참고한다.
        1. \<header> : 추가될 헤더를 설정한다.
    * 예제
        ```{.xml}
        <directory url="/addheader">
            <filters>
                <header_adding>
                    <adding_condition header="Content-Length" compare_op="GreaterThan" value="500" />
                    <header sort="Cache-Control" value="no-cache" />
                    <header sort="Pragma" value="no-cache" />
                </header_adding>
            </filters>
        </directory>
        ```

1. \<charset_encoding> 노드
    * 응답에 Charset을 변경한다.
    * 속성
        1. source_charset : 리소스의 현재 charset을 설정한다. 자바에서 지원하는 charset 만이 설정 가능하다.
        1. target_charset : 변경하고자는 charset을 설정한다. 자바에서 지원하는 charset 만이 설정 가능하다.
    * 부모 노드 : <filters>
    * 자식 노드 : 없음
    * 예제
        ```{.xml}
        <directory url="/charsetChange">
            <filters>
                <charset_encoding source_charset="utf-8" target_charset="utf-16le"/>
            </filters>
        </directory>
        ```

1. \<content_encoding> 노드
    * 응답에 컨텐츠 인코딩(압축)을 설정한다.
    * 속성
        1. coding : 인코딩 타입을 설정한다. 현재로써는 “gzip”, “deflate” 값만이 설정 가능하다.
    * 부모 노드 : <filters>
    * 자식 노드 : 없음
    * 예제
        ```{.xml}
        <directory url="/gzip">
            <filters>
                <content_encoding coding="gzip"/>
            </filters>
        </directory>
        ```
     