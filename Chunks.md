nHibernate log markers:
        2015-04-15 11:52:57,426 [21] INFO  Common
        2015-04-15 11:52:57,427 [21] DEBUG NHibernate.Loader.Criteria.CriteriaQueryTranslator
        2015-04-15 11:52:57,429 [21] INFO  NHibernate.Loader.Loader
        2015-04-15 11:52:57,429 [21] DEBUG NHibernate.SQL
        2015-04-15 11:52:57,508 [21] DEBUG NHibernate.Loader.Loader
        2015-04-15 11:52:57,508 [21] DEBUG NHibernate.Persister.Entity.AbstractEntityPersister
        2015-04-15 11:52:57,773 [21] DEBUG NHibernate.Impl.SessionImpl
        2015-04-15 11:52:58,038 [21] DEBUG NHibernate.Loader.Custom.Sql.SQLCustomQuery

Supported log4net settings:

      <log4net debug="false">
        <root>
          <level value="NONE" />
        </root>
        <logger name="Common">
          <level value="INFO" />
          <appender-ref ref="rollingFileCommon" />
          <appender-ref ref="NHibernate.Profiler" />
        </logger>
        <logger name="Audit">
          <level value="INFO" />
          <appender-ref ref="rollingFileAudit" />
          <appender-ref ref="AdoNetAppender_PGSQL" />
        </logger>
        <logger name="Nevda.TaMo.Web.Code.Log4NetLogger">
          <level value="ALL" />
          <appender-ref ref="RollingFileAppender" />
        </logger>
        <!--
        <logger name="NHibernate" additivity="false">
          <level value="ALL"/>
          <appender-ref ref="NHibernateTraceAppender" />
        </logger>
        -->
        <logger name="NHibernate.Transaction.AdoTransaction">
          <level value="DEBUG" />
          <appender-ref ref="NHibernate.Profiler" />
        </logger>
        <logger name="NHibernate.Loader">
          <level value="DEBUG" />
          <appender-ref ref="NHibernate.Profiler" />
        </logger>
        <logger name="NHibernate.SQL">
          <level value="DEBUG" />
          <appender-ref ref="NHibernate.Profiler" />
          <appender-ref ref="NHibernateTraceAppender" />
        </logger>
        <logger name="NHibernate.Impl.SessionImpl">
          <level value="DEBUG" />
          <appender-ref ref="NHibernate.Profiler" />
        </logger>
        <logger name="NHibernate.Persister.Entity.AbstractEntityPersister">
          <level value="DEBUG" />
          <appender-ref ref="NHibernate.Profiler" />
        </logger>
        <logger name="NHibernate.Cfg.Environment">
          <level value="ALL" />
          <appender-ref ref="NHibernate.Profiler" />
        </logger>
        <appender name="RollingFileAppender" type="log4net.Appender.RollingFileAppender, log4net">
          <encoding value="utf-8" />
          <file value="Logs\ExceptionLog-" />
          <appendToFile value="true" />
          <rollingStyle value="Date" />
          <staticLogFileName value="false" />
          <datePattern value="yyyy-MM-dd&quot;.xml&quot;" />
          <layout type="log4net.Layout.XmlLayoutSchemaLog4j" />
        </appender>
        <appender name="console" type="log4net.Appender.ColoredConsoleAppender, log4net">
          <filter type="log4net.Filter.LevelRangeFilter">
            <levelMin value="ERROR" />
            <levelMax value="FATAL" />
          </filter>
          <layout type="log4net.Layout.PatternLayout,log4net">
            <param name="ConversionPattern" value="%d [%t] %-5p %c - %m%n" />
          </layout>
          <mapping>
            <level value="INFO" />
            <foreColor value="White" />
            <backColor value="Green" />
          </mapping>
          <mapping>
            <level value="WARN" />
            <foreColor value="White" />
            <backColor value="Yellow" />
          </mapping>
          <mapping>
            <level value="ERROR" />
            <foreColor value="White" />
            <backColor value="Red" />
          </mapping>
          <mapping>
            <level value="FATAL" />
            <foreColor value="White, HighIntensity" />
            <backColor value="Red, HighIntensity" />
          </mapping>
        </appender>
        <appender name="rollingFileCommon" type="log4net.Appender.RollingFileAppender,log4net">
          <encoding value="utf-8" />
          <param name="File" value="logs/log_common.log" />
          <param name="AppendToFile" value="false" />
          <param name="RollingStyle" value="Date" />
          <param name="DatePattern" value="yyyy.MM.dd" />
          <param name="StaticLogFileName" value="true" />
          <layout type="log4net.Layout.PatternLayout,log4net">
            <param name="ConversionPattern" value="%d [%t] %-5p %c - %m%n" />
          </layout>
        </appender>
        <appender name="rollingFileAudit" type="log4net.Appender.RollingFileAppender,log4net">
          <encoding value="utf-8" />
          <param name="File" value="logs/log_audit.log" />
          <param name="AppendToFile" value="true" />
          <param name="RollingStyle" value="Date" />
          <param name="DatePattern" value="yyyy.MM.dd" />
          <param name="StaticLogFileName" value="true" />
          <layout type="log4net.Layout.PatternLayout,log4net">
            <param name="ConversionPattern" value="%d [%t] %-5p %c - %m%n" />
          </layout>
        </appender>
        <appender name="NHibernate.Profiler" type="log4net.Appender.RollingFileAppender,log4net">
          <encoding value="utf-8" />
          <param name="File" value="logs/log_profiler.log" />
          <param name="AppendToFile" value="false" />
          <param name="RollingStyle" value="Date" />
          <param name="DatePattern" value="yyyy.MM.dd" />
          <param name="StaticLogFileName" value="true" />
          <layout type="log4net.Layout.PatternLayout,log4net">
            <param name="ConversionPattern" value="%d [%t] %-5p %c - %m%n" />
          </layout>
        </appender>
        <appender name="NHibernateTraceAppender" type="log4net.Appender.TraceAppender">
          <filter type="log4net.Filter.LevelRangeFilter">
            <levelMin value="ERROR"/>
            <levelMax value="FATAL"/>
          </filter>
          <layout type="log4net.Layout.PatternLayout">
            <conversionPattern value="%date [%thread] %-5level %logger [%property{NDC}] - %message%newline" />
          </layout>
        </appender>
        <appender name="AdoNetAppender_PGSQL" type="log4net.Appender.AdoNetAppender">
          <connectionType value="Npgsql.NpgsqlConnection, Npgsql" />
          <!-- 
          <connectionString value="Server=92.62.138.9;Database=TaMo-2014.09.23;User Id=TaMo;Password=asd123;Port=5432;" />
          -->
          <connectionString value="Server=92.62.138.9;Database=TaMo;User Id=TaMo;Password=asd123;Port=5437;" />
          <commandText value="INSERT INTO log4net_audit (thread,level,logger,message) VALUES (:thread, :log_level, :logger, :message)" />
          <bufferSize value="1" />
          <parameter>
            <parameterName value="thread" />
            <dbType value="String" />
            <size value="255" />
            <layout type="log4net.Layout.PatternLayout,log4net">
              <conversionPattern value="%thread" />
            </layout>
          </parameter>
          <parameter>
            <parameterName value="log_level" />
            <dbType value="String" />
            <size value="50" />
            <layout type="log4net.Layout.PatternLayout,log4net">
              <conversionPattern value="%level" />
            </layout>
          </parameter>
          <parameter>
            <parameterName value="logger" />
            <dbType value="String" />
            <size value="255" />
            <layout type="log4net.Layout.PatternLayout,log4net">
              <conversionPattern value="%logger" />
            </layout>
          </parameter>
          <parameter>
            <parameterName value="message" />
            <dbType value="String" />
            <size value="4000" />
            <layout type="log4net.Layout.PatternLayout,log4net">
              <conversionPattern value="%message" />
            </layout>
          </parameter>
        </appender>    
      </log4net>
