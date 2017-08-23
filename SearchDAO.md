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
import java.sql.Statement;
import java.util.ArrayList;
import java.util.List;

import fjs.cs.action.form.CustomerForm;
import fjs.cs.action.form.SearchForm;
import fjs.cs.common.ConnectDB;

public class SearchDAO {
	ConnectDB connectDB = new ConnectDB();
	Connection conn = null;
	PreparedStatement ps = null;
	ResultSet rs = null;

	public List<CustomerForm> searchCustomers(SearchForm searchForm) {
		List<CustomerForm> customers = new ArrayList<CustomerForm>();
		StringBuffer query = new StringBuffer();
		query.append("SELECT * FROM CUSTOMERS WHERE SEX = '"+searchForm.getSex()+"'");
		if(searchForm.getCustomerName() != null ||
				!searchForm.getCustomerName().isEmpty()|| !searchForm.equals("")){
			query.append(" AND CUSTOMERNAME LIKE '%"+searchForm.getCustomerName()+"%'");
		}
		if(searchForm.getBirthDayStart().length() != 0){
			query.append(" AND CONVERT(date, BIRTHDAY) BETWEEN '"+searchForm.getBirthDayStart()+"'");
		}
		if(searchForm.getBirthDayEnd().length() != 0){
			query.append(" AND '"+searchForm.getBirthDayEnd()+"'");
		}
		System.out.println(query.toString());
		try {
			Statement statement = connectDB.getConnection().createStatement();
			ResultSet rs = statement.executeQuery(query.toString());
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

}
