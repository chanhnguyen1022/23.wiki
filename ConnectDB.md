/**
 *@author chanh-nm,
 * @(#)Connect database .java 01-00 2017/08/16.
 * Copyright(C) FUJINET CO., LTD.
 * Version 1.1.
 */
package fjs.cs.common;

import java.sql.Connection;
import java.sql.DriverManager;

public class ConnectDB {
	/**
	 * The function uses a database connection
	 */
	public static Connection getConnection() {
		try {
			Class.forName("net.sourceforge.jtds.jdbc.Driver");

			/**
			 * URL Contains the path to the database
			 */
			String url = "jdbc:jtds:sqlserver://localhost:1433/StrutsProject";
			Connection conn = DriverManager
					.getConnection(url, "sa", "Abc12345");
			return conn;
			/**
			 * Returns the result if the connection succeeds and null if connect
			 * fails
			 * */
		} catch (Exception e) {
			// TODO: handle exception
			e.printStackTrace();
		}
		return null;
	}
}