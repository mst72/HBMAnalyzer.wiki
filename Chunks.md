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
    ...
    <logger name="Common">
      <level value="INFO" />
      <appender-ref ref="rollingFileCommon" />
      <appender-ref ref="NHibernate.Profiler" />
    </logger>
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
  </log4net>
