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
import java.sql.SQLException;
import java.sql.Statement;
import java.util.ArrayList;
import java.util.Date;
import java.util.List;

import fjs.cs.action.form.EditForm;
import fjs.cs.common.ConnectDB;
import fjs.cs.action.form.CustomerForm;

public class CustomerDAO {
	ConnectDB connectDB = new ConnectDB();
	Connection conn = null;
	PreparedStatement ps = null;
	ResultSet rs = null;
	private final int LIMIT = 5;

	public List<CustomerForm> getAllcustomers(int index) {
		/**
		 *
		 * 
		 * 
		 */
		List<CustomerForm> customers = new ArrayList<CustomerForm>();
		try {
			String query = "SELECT * FROM ( SELECT *, ROW_NUMBER() OVER (ORDER BY USERID) as row FROM CUSTOMERS ) a WHERE row > ? and row <= ?";
			PreparedStatement ps = connectDB.getConnection().prepareStatement(
					query);
			int start = index * LIMIT;
			ps.setInt(1, start);
			int end = start + LIMIT;
			ps.setInt(2, end);
			rs = ps.executeQuery();
			while (rs.next()) {
				CustomerForm customer = new CustomerForm();
				customer.setUserid(rs.getInt("userid"));
				customer.setCustomerName(rs.getString("customerName"));
				customer.setSex(rs.getString("sex"));
				customer.setBirthDay(rs.getString("birthDay"));
				customer.setAddress(rs.getString("address"));
				customers.add(customer);
			}
		} catch (Exception e) {
			e.printStackTrace();
		}
		return customers;
	}
	/**
	 * 
	 The function uses the customer count in the database by counting the
	 * customerid. Returns the result that the number of customers is in the
	 * databse (re turn count). Count is used for paging.
	 * 
	 * @return count
	 * @throws SQLException
	 */
	public int countCustomers() throws SQLException {
		int count = 0;
		Statement statement = connectDB.getConnection().createStatement();
		ResultSet rs = statement
				.executeQuery("SELECT Count(USERID) FROM CUSTOMERS");
		while (rs.next()) {
			count = rs.getInt(1);
		}
		return count;
	}
	/**
	 * 
	 * The function used to delete the customer in the database. Delete customer
	 * information based on cusomerid
	 * 
	 */
	public void deleted(int i) throws SQLException {
		Statement statement = connectDB.getConnection().createStatement();
		statement.executeUpdate("DELETE FROM CUSTOMERS WHERE USERID=" + i);
	}
	public static boolean updateCustomer(String customerName, String sex,String birthDay,String address,String email, Date insert, int insertPSN) throws SQLException {
		String sql= "UPDATE CUSTOMER SET CUSTOMERNAME=?, SEX=?, BIRTHDAY=?, ADDRESS=?, EMAIL=?,INSERT=?,INSERTPSN=?";
		EditForm ed=new EditForm();
		PreparedStatement ud=ConnectDB.getConnection().prepareStatement(sql);
		 ud.setString(1,ed.getCustomerName());
		 ud.setString(2,ed.getSex());
		 ud.setString(3,ed.getBirthDay());
		 ud.setString(4,ed.getAddress());
		 ud.setInt(5,ed.getInsertPSN());
		 ud.setDate(6,(java.sql.Date) ed.getInsert());
		 
//		int row=ud.executeUpdate();
//		if(row >0){
			return true;
		}
//	} catch (SQLException e) {
//		// TODO: handle exception
//		e.printStackTrace();
//	}catch (ClassNotFoundException e) {
//		// TODO: handle exception
//		e.printStackTrace();
//	} finally {
//		try {
//			if (ud!=null){
//				ud.close();
//			}
//			if ()
//		}
//		return false;
//		
	}
