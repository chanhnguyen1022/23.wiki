/**
 *@author chanh-nm,
 * @(#)Connect database .java 01-00 2017/08/16.
 * Copyright(C) FUJINET CO., LTD.
 * Version 1.1.
 */
package fjs.cs.dao;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import fjs.cs.common.ConnectDB;

public class UserLoginDAO {
	/**
	 * The function checks the username and password entered do not match the
	 * data on the database
	 */
	public boolean authenticate(String UserId, String Password) {
		ConnectDB connectDB = new ConnectDB();
		Connection conn = null;
		PreparedStatement ps = null;
		ResultSet rs = null;
		try {
			conn = connectDB.getConnection();
			/**
			 * 
			 *Query uses to retrieve USERID and PASSWORD values ​​from the
			 * database
			 */
			String sql = " SELECT *FROM MSTUSER WHERE USERID=? AND PASSWORD=?";
			ps = conn.prepareStatement(sql);
			ps.setString(1, UserId);
			ps.setString(2, Password);
			rs = ps.executeQuery();
			/**
			 * If the username and password entered match the database then
			 * return true otherwise the return false
			 */
			if (rs.next()) {
				return true;
			}
		} catch (Exception e) {
			e.printStackTrace();
		} finally {
			try {
				rs.close();
				ps.close();
				conn.close();

			} catch (Exception e) {
				e.printStackTrace();
			}
		}
		return false;
	}
}