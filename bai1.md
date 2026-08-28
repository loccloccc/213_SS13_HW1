1. McpClientConfig.java
   package com.rikkeiexpress.config;

import io.modelcontextprotocol.client.McpClient;
import io.modelcontextprotocol.client.McpSyncClient;
import io.modelcontextprotocol.client.transport.ServerParameters;
import io.modelcontextprotocol.client.transport.StdioClientTransport;
import io.modelcontextprotocol.json.McpJsonDefaults;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.nio.file.Path;
import java.time.Duration;
import java.util.ArrayList;
import java.util.List;

@Configuration
public class McpClientConfig {

    private static final Duration MCP_TIMEOUT =
            Duration.ofSeconds(15);

    private static final String POSTGRES_URL =
            "postgresql://localhost:5432/rikkei_logistics_db";

    private static final String LOGISTICS_PATH =
            "C:/data/logistics/";

    /**
     * Chuẩn hóa Windows Path.
     */
    private String normalizeWindowsPath(String path) {
        return Path.of(path)
                .toAbsolutePath()
                .normalize()
                .toString();
    }

    /**
     * PostgreSQL MCP Client
     */
    @Bean(
            name = "postgresMcpClient",
            destroyMethod = "closeGracefully"
    )
    public McpSyncClient postgresMcpClient() {

        List<String> args = new ArrayList<>();

        args.add("/c");
        args.add("npx");
        args.add("-y");
        args.add("@modelcontextprotocol/server-postgres");
        args.add(POSTGRES_URL);

        ServerParameters serverParameters =
                ServerParameters.builder("cmd.exe")
                        .args(args)
                        .build();

        McpSyncClient client = McpClient
                .sync(
                        new StdioClientTransport(
                                serverParameters,
                                McpJsonDefaults.getMapper()
                        )
                )
                .requestTimeout(MCP_TIMEOUT)
                .build();

        // MCP Handshake
        client.initialize();

        return client;
    }

    /**
     * FileSystem MCP Client
     */
    @Bean(
            name = "filesystemMcpClient",
            destroyMethod = "closeGracefully"
    )
    public McpSyncClient filesystemMcpClient() {

        String logisticsPath =
                normalizeWindowsPath(LOGISTICS_PATH);

        List<String> args = new ArrayList<>();

        args.add("/c");
        args.add("npx");
        args.add("-y");
        args.add("@modelcontextprotocol/server-filesystem");
        args.add(logisticsPath);

        ServerParameters serverParameters =
                ServerParameters.builder("cmd.exe")
                        .args(args)
                        .build();

        McpSyncClient client = McpClient
                .sync(
                        new StdioClientTransport(
                                serverParameters,
                                McpJsonDefaults.getMapper()
                        )
                )
                .requestTimeout(MCP_TIMEOUT)
                .build();

        // MCP Handshake
        client.initialize();

        return client;
    }
}
2. logback-spring.xml

Đặt tại:

src/main/resources/logback-spring.xml
<?xml version="1.0" encoding="UTF-8"?>

<configuration>

    <!--
        Ghi log vào System.err thay vì System.out.
        stdout được giữ sạch cho MCP JSON-RPC.
    -->
    <appender name="STDERR"
              class="ch.qos.logback.core.ConsoleAppender">

        <target>System.err</target>

        <encoder>
            <pattern>
                %d{yyyy-MM-dd HH:mm:ss.SSS}
                [%thread]
                %-5level
                %logger{36} - %msg%n
            </pattern>
        </encoder>

    </appender>


    <!-- Spring Framework -->
    <logger name="org.springframework"
            level="INFO"
            additivity="false">

        <appender-ref ref="STDERR"/>

    </logger>


    <!-- Hibernate -->
    <logger name="org.hibernate"
            level="WARN"
            additivity="false">

        <appender-ref ref="STDERR"/>

    </logger>


    <!-- Application -->
    <logger name="com.rikkeiexpress"
            level="INFO"
            additivity="false">

        <appender-ref ref="STDERR"/>

    </logger>


    <!-- MCP SDK -->
    <logger name="io.modelcontextprotocol"
            level="INFO"
            additivity="false">

        <appender-ref ref="STDERR"/>

    </logger>


    <!-- Root -->
    <root level="INFO">

        <appender-ref ref="STDERR"/>

    </root>

</configuration>
3. application.yml

Đặt tại:

src/main/resources/application.yml
spring:
application:
name: rikkei-express-mcp-client

main:
banner-mode: "off"
4. Nếu muốn kiểm tra cả hai MCP Server đã nhận Tools

Có thể thêm một Bean runner để test:

package com.rikkeiexpress.config;

import io.modelcontextprotocol.client.McpSyncClient;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.boot.CommandLineRunner;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class McpTestConfig {

    @Bean
    public CommandLineRunner testMcpClients(
            @Qualifier("postgresMcpClient")
            McpSyncClient postgresClient,

            @Qualifier("filesystemMcpClient")
            McpSyncClient filesystemClient
    ) {

        return args -> {

            System.err.println(
                    "===== MCP CONNECTION TEST ====="
            );

            var postgresTools =
                    postgresClient.listTools();

            System.err.println(
                    "PostgreSQL MCP connected successfully!"
            );

            System.err.println(
                    "PostgreSQL tools: "
                    + postgresTools.tools().size()
            );


            var filesystemTools =
                    filesystemClient.listTools();

            System.err.println(
                    "Filesystem MCP connected successfully!"
            );

            System.err.println(
                    "Filesystem tools: "
                    + filesystemTools.tools().size()
            );


            System.err.println(
                    "===== ALL MCP SERVERS READY ====="
            );
        };
    }
}
5. Log mong muốn khi chạy

Nếu chạy thành công, console của bạn sẽ có dạng:

===== MCP CONNECTION TEST =====

PostgreSQL MCP connected successfully!
PostgreSQL tools: 3

Filesystem MCP connected successfully!
Filesystem tools: 14

===== ALL MCP SERVERS READY =====

Hoặc nếu muốn log chi tiết hơn:

2026-08-27 20:15:01.123 [main] INFO  c.r.config.McpClientConfig -
Starting PostgreSQL MCP Client

2026-08-27 20:15:03.456 [main] INFO  c.r.config.McpClientConfig -
PostgreSQL MCP handshake successful

2026-08-27 20:15:04.123 [main] INFO  c.r.config.McpClientConfig -
Starting Filesystem MCP Client

2026-08-27 20:15:06.321 [main] INFO  c.r.config.McpClientConfig -
Filesystem MCP handshake successful

===== MCP CONNECTION TEST =====

PostgreSQL MCP connected successfully!
PostgreSQL tools: 3

Filesystem MCP connected successfully!
Filesystem tools: 14

===== ALL MCP SERVERS READY =====
6. Lệnh chạy thử MCP Server riêng trên Windows

PostgreSQL:

npx -y @modelcontextprotocol/server-postgres postgresql://localhost:5432/rikkei_logistics_db

Filesystem:

npx -y @modelcontextprotocol/server-filesystem C:/data/logistics/

Và trong Java, chúng ta tương đương với:

cmd.exe
↓
/c
↓
npx -y @modelcontextprotocol/server-postgres ...

và:

cmd.exe
↓
/c
↓
npx -y @modelcontextprotocol/server-filesystem C:\data\logistics