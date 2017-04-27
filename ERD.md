`
<?xml version="1.0" encoding="utf-8" ?>
<!-- SQL XML created by WWW SQL Designer, https://github.com/ondras/wwwsqldesigner/ -->
<!-- Active URL: http://ondras.zarovi.cz/sql/demo/?keyword=default -->
<sql>
<datatypes db="mysql">
<group color="rgb(238,238,170)" label="Numeric">
<type label="Integer" quote="" sql="INTEGER" length="0"/>
<type label="TINYINT" quote="" sql="TINYINT" length="0"/>
<type label="SMALLINT" quote="" sql="SMALLINT" length="0"/>
<type label="MEDIUMINT" quote="" sql="MEDIUMINT" length="0"/>
<type label="INT" quote="" sql="INT" length="0"/>
<type label="BIGINT" quote="" sql="BIGINT" length="0"/>
<type label="Decimal" quote="" sql="DECIMAL" length="1" re="DEC"/>
<type label="Single precision" quote="" sql="FLOAT" length="0"/>
<type label="Double precision" quote="" sql="DOUBLE" length="0" re="DOUBLE"/>
</group>

<group color="rgb(255,200,200)" label="Character">
<type label="Char" quote="'" sql="CHAR" length="1"/>
<type label="Varchar" quote="'" sql="VARCHAR" length="1"/>
<type label="Text" quote="'" sql="MEDIUMTEXT" length="0" re="TEXT"/>
<type label="Binary" quote="'" sql="BINARY" length="1"/>
<type label="Varbinary" quote="'" sql="VARBINARY" length="1"/>
<type label="BLOB" quote="'" sql="BLOB" length="0" re="BLOB"/>
</group>

<group color="rgb(200,255,200)" label="Date &amp; Time">
<type label="Date" quote="'" sql="DATE" length="0"/>
<type label="Time" quote="'" sql="TIME" length="0"/>
<type label="Datetime" quote="'" sql="DATETIME" length="0"/>
<type label="Year" quote="" sql="YEAR" length="0"/>
<type label="Timestamp" quote="'" sql="TIMESTAMP" length="0"/>
</group>

<group color="rgb(200,200,255)" label="Miscellaneous">
<type label="ENUM" quote="" sql="ENUM" length="1"/>
<type label="SET" quote="" sql="SET" length="1"/>
<type label="Bit" quote="" sql="bit" length="0"/>
</group>
</datatypes><table x="50" y="56" name="M_CURRENCY">
<row name="id" null="0" autoincrement="1">
<datatype>TINYINT(3)</datatype>
<comment>通貨コード</comment>
</row>
<row name="currency_name" null="0" autoincrement="0">
<datatype>VARCHAR(50)</datatype>
<comment>通貨名称</comment>
</row>
<row name="created" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>登録日時</comment>
</row>
<row name="updated" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>更新日時</comment>
</row>
<key type="PRIMARY" name="">
<part>id</part>
</key>
<comment>通貨</comment>
</table>
<table x="284" y="46" name="M_CURRENCY_PAIR">
<row name="id" null="0" autoincrement="1">
<datatype>TINYINT(4)</datatype>
<comment>通貨ペアコード</comment>
</row>
<row name="pair_name" null="0" autoincrement="0">
<datatype>VARCHAR(50)</datatype>
<comment>通貨ペア名称</comment>
</row>
<row name="currency_cd_1" null="0" autoincrement="0">
<datatype>TINYINT(3)</datatype>
<relation table="M_CURRENCY" row="id" />
<comment>通貨1</comment>
</row>
<row name="currency_cd_2" null="0" autoincrement="0">
<datatype>TINYINT(3)</datatype>
<relation table="M_CURRENCY" row="id" />
<comment>通貨2</comment>
</row>
<row name="created" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>登録日時</comment>
</row>
<row name="updated" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>更新日時</comment>
</row>
<key type="PRIMARY" name="">
<part>id</part>
</key>
<comment>通貨ペア</comment>
</table>
<table x="1102" y="502" name="M_TIME_FEET">
<row name="id" null="0" autoincrement="1">
<datatype>TINYINT(2)</datatype>
<comment>時間足コード</comment>
</row>
<row name="time_chart_name" null="0" autoincrement="0">
<datatype>VARCHAR(50)</datatype>
<comment>時間足名称</comment>
</row>
<row name="created" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>登録日時</comment>
</row>
<row name="updated" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>更新日時</comment>
</row>
<key type="PRIMARY" name="">
<part>id</part>
</key>
<comment>時間足</comment>
</table>
<table x="1098" y="299" name="M_TECH_ANALYZES">
<row name="id" null="0" autoincrement="1">
<datatype>TINYINT(2)</datatype>
<comment>テクニカル手法コード</comment>
</row>
<row name="technical_name" null="0" autoincrement="0">
<datatype>VARCHAR(100)</datatype>
<comment>テクニカル手法名称</comment>
</row>
<row name="created" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>登録日時</comment>
</row>
<row name="updated" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>更新日時</comment>
</row>
<key type="PRIMARY" name="">
<part>id</part>
</key>
<comment>テクニカル手法</comment>
</table>
<table x="52" y="251" name="M_ISSUES_INDEX">
<row name="id" null="0" autoincrement="1">
<datatype>TINYINT(2)</datatype>
<comment>指標コード</comment>
</row>
<row name="index_name" null="0" autoincrement="0">
<datatype>VARCHAR(100)</datatype>
<comment>指標名称</comment>
</row>
<row name="issue_day" null="1" autoincrement="0">
<datatype>DATETIME</datatype>
<default>NULL</default><comment>指標発表日時</comment>
</row>
<row name="created" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>登録日時</comment>
</row>
<row name="updated" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>更新日時</comment>
</row>
<key type="PRIMARY" name="">
<part>id</part>
</key>
<comment>指標発表</comment>
</table>
<table x="528" y="213" name="M_DISP_PATTERN">
<row name="id" null="0" autoincrement="1">
<datatype>TINYINT(3)</datatype>
<comment>表示パターンコード</comment>
</row>
<row name="currency_pair_id" null="0" autoincrement="0">
<datatype>TINYINT(4)</datatype>
<relation table="M_CURRENCY_PAIR" row="id" />
<comment>通貨ペアコード</comment>
</row>
<row name="time_chart_id" null="0" autoincrement="0">
<datatype>TINYINT(2)</datatype>
<relation table="M_TIME_FEET" row="id" />
<comment>時間足コード</comment>
</row>
<row name="created" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>登録日時</comment>
</row>
<row name="updated" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>更新日時</comment>
</row>
<key type="PRIMARY" name="">
<part>id</part>
</key>
<comment>表示パターン</comment>
</table>
<table x="800" y="28" name="M_RULE_WINS">
<row name="id" null="0" autoincrement="1">
<datatype>TINYINT(4)</datatype>
<comment>条件コード</comment>
</row>
<row name="disp_pattern_id" null="0" autoincrement="0">
<datatype>TINYINT(3)</datatype>
<relation table="M_DISP_PATTERN" row="id" />
<comment>表示パターンコード</comment>
</row>
<row name="min_get_pips" null="0" autoincrement="0">
<datatype>SMALLINT(4)</datatype>
<comment>最低獲得pips</comment>
</row>
<row name="limit_time" null="0" autoincrement="0">
<datatype>MEDIUMINT</datatype>
<comment>制限時間</comment>
</row>
<row name="created" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>登録日時</comment>
</row>
<row name="updated" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>更新日時</comment>
</row>
<key type="PRIMARY" name="">
<part>id</part>
</key>
<comment>勝利条件</comment>
</table>
<table x="1012" y="16" name="H_SIGNAL_PROVISION">
<row name="id" null="0" autoincrement="0">
<datatype>VARCHAR(15)</datatype>
<comment>配信履歴ID</comment>
</row>
<row name="disp_pattern_id" null="0" autoincrement="0">
<datatype>TINYINT(3)</datatype>
<comment>表示パターンコード</comment>
</row>
<row name="technical_id" null="0" autoincrement="0">
<datatype>TINYINT(2)</datatype>
<relation table="M_TECH_ANALYZES" row="id" />
<comment>テクニカル手法コード</comment>
</row>
<row name="rule_id" null="0" autoincrement="0">
<datatype>TINYINT(4)</datatype>
<default>NULL</default><relation table="M_RULE_WINS" row="id" />
<comment>条件ID</comment>
</row>
<row name="provision_time" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>シグナル配信日時</comment>
</row>
<row name="result" null="0" autoincrement="0">
<datatype>TINYINT(1)</datatype>
<comment>配信結果</comment>
</row>
<row name="created" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>登録日時</comment>
</row>
<row name="updated" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>更新日時</comment>
</row>
<key type="PRIMARY" name="">
<part>id</part>
</key>
<comment>シグナル配信履歴</comment>
</table>
<table x="102" y="500" name="U_INFO">
<row name="id" null="0" autoincrement="1">
<datatype>INT</datatype>
<comment>ユーザID</comment>
</row>
<row name="email" null="0" autoincrement="0">
<datatype>VARCHAR(100)</datatype>
<comment>e-mail</comment>
</row>
<row name="pw" null="0" autoincrement="0">
<datatype>VARCHAR(20)</datatype>
<comment>password</comment>
</row>
<row name="created" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>登録日時</comment>
</row>
<row name="updated" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>更新日時</comment>
</row>
<key type="PRIMARY" name="">
<part>id</part>
</key>
<comment>ユーザ情報</comment>
</table>
<table x="353" y="502" name="U_POSITION">
<row name="id" null="0" autoincrement="1">
<datatype>INT</datatype>
<comment>ポジションID</comment>
</row>
<row name="user_id" null="0" autoincrement="0">
<datatype>INT</datatype>
<relation table="U_INFO" row="id" />
<comment>ユーザID</comment>
</row>
<row name="position_datetime" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>日時</comment>
</row>
<row name="long_or_short" null="0" autoincrement="0">
<datatype>TINYINT(1)</datatype>
<comment>売買</comment>
</row>
<row name="profit_and_loss" null="0" autoincrement="0">
<datatype>INT</datatype>
<comment>損益</comment>
</row>
<row name="created" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>登録日時</comment>
</row>
<row name="updated" null="0" autoincrement="0">
<datatype>DATETIME</datatype>
<comment>更新日時</comment>
</row>
<key type="PRIMARY" name="">
<part>id</part>
</key>
<comment>ポジション</comment>
</table>
</sql>
`