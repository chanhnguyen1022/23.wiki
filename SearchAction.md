/**
 *@author chanh-nm,
 * @(#)Connect database .java 01-00 2017/08/16.
 * Copyright(C) FUJINET CO., LTD.
 * Version 1.1.
 */
package fjs.cs.action;

import java.util.List;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.apache.struts.action.*;

import fjs.cs.action.form.CustomerForm;
import fjs.cs.action.form.SearchForm;
import fjs.cs.dao.SearchDAO;

public class SearchAction extends Action {
	public ActionForward execute(ActionMapping mapping, ActionForm form, HttpServletRequest request,
			HttpServletResponse response) throws Exception {
		SearchForm searchForm = (SearchForm) form;
		SearchDAO dao = new SearchDAO();
		List<CustomerForm> list = dao.searchCustomers(searchForm);
		System.out.println(list.toString());
		request.setAttribute("list", list);
		request.setAttribute("start", 0);
		request.setAttribute("all", 0);
		return mapping.findForward("result");
	}
}
